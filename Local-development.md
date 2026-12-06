# Uruchomienie projektu

Backend i PostgreSQL można uruchomić przez Docker Compose. Panel administratora działa w Vite, a aplikacja mobilna na emulatorze lub telefonie. Logowanie korzysta z Firebase Authentication projektu dev.

## Wymagane narzędzia

| Narzędzie | Wersja i zastosowanie |
|---|---|
| Git | Pobranie kodu i aktualizacje |
| Docker z Compose v2 | Kontenery Linux dla bazy i backendu; Testcontainers |
| Java 21 | Backend w IDE i testy Maven; zbędna na hoście przy samym Compose |
| Maven Wrapper | `backend/mvnw` lub `mvnw.cmd` pobiera Mavena 3.9.16 |
| Node.js 24 i npm | Panel webowy; wersję wskazuje `web/.nvmrc` |
| Flutter 3.47.7 stable / Dart 3.13.5 | Aplikacja mobilna i testy |
| Android SDK oraz emulator lub telefon | Uruchomienie Androida |
| macOS i Xcode | Budowanie i uruchamianie iOS |

Dla Androida sprawdź instalację przez `flutter doctor` i `flutter devices`. Pierwszy build pobiera zależności Gradle i SDK. Docker, emulator i kompilacja potrzebują jednocześnie wolnej pamięci RAM oraz miejsca na dysku.

## 1. Pobranie kodu

```sh
git clone https://github.com/studioforyou/zpi-studio.git
cd zpi-studio
git switch main
git pull --ff-only origin main
```

Dalsze komendy wykonuj z katalogu wskazanego w danym kroku. Wartości `YOUR_…` zastąp własnymi.

## 2. Konfiguracja backendu

Skopiuj `.env.example` do `.env`:

- PowerShell: `Copy-Item .env.example .env`;
- macOS/Linux: `cp .env.example .env`.

Ustaw `LOCAL_DB_USER` i `LOCAL_DB_PASSWORD`. Do podstawowego uruchomienia użyj:

```dotenv
FIREBASE_PROJECT_ID=studioforyou-dev
MAIL_PROVIDER=LOG
PUSH_PROVIDER=LOG
INVITATION_LINK_BASE_URL=http://10.0.2.2:5173/invite
```

Dostarczony szablon ma `PUSH_PROVIDER=FCM`. Zmień tę wartość na `LOG`, jeśli chcesz sprawdzać powiadomienia bez wysyłania ich na telefon. Oba tryby korzystają z tej samej skrzynki powiadomień i ustawień studia.

Utwórz katalog `secrets/`. Przyjmowanie zaproszeń i rzeczywista wysyłka push wymagają klucza odpowiedniego konta serwisowego w `secrets/firebase-admin.json`. Compose montuje go tylko do odczytu. Weryfikacja tokenów użytkowników korzysta z publicznych kluczy Google i działa bez tego pliku.

`.env` i `secrets/` są ignorowane przez Git. Konfiguracje klienckie Firebase zapisane w repozytorium wskazują właściwy projekt; klucz Admin SDK zapewnia backendowi osobne uprawnienia administracyjne.

## 3. Uruchomienie PostgreSQL i API

Z katalogu głównego:

```sh
docker compose up -d --build
docker compose ps
docker compose logs --tail=100 backend
```

Backend startuje po healthchecku PostgreSQL. Flyway aktualizuje schemat, a profil `dev` ładuje dane testowe.

| Element | Adres |
|---|---|
| API | `http://localhost:8080` |
| Ping | `http://localhost:8080/api/ping` |
| Healthcheck | `http://localhost:8080/actuator/health` |
| Swagger UI | `http://localhost:8080/swagger-ui/index.html` |
| OpenAPI | `http://localhost:8080/v3/api-docs` |
| PostgreSQL | `localhost:5432`, baza `zpi_studio`, dane z `.env` |

W sieci Compose backend łączy się z `postgres:5432`. Z komputera używaj `localhost:5432`. Nazwa `localhost` wewnątrz kontenera odnosi się do tego kontenera.

Dane PostgreSQL są w wolumenie `postgres_data`, a załączniki w `backend_files`. `docker compose stop` zatrzymuje usługi; `docker compose down` usuwa kontenery i sieć, zachowując nazwane wolumeny. Usunięcie wolumenu usuwa zapisane w nim dane. Osobną bazę do demonstracji opisuje [instrukcja bazy](Database-instructions).

### Uruchomienie backendu w IDE

Uruchom samą bazę: `docker compose up -d postgres`. W środowisku procesu Java ustaw:

```dotenv
SPRING_PROFILES_ACTIVE=dev
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/zpi_studio
SPRING_DATASOURCE_USERNAME=YOUR_LOCAL_DB_USER
SPRING_DATASOURCE_PASSWORD=YOUR_LOCAL_DB_PASSWORD
FIREBASE_PROJECT_ID=studioforyou-dev
MAIL_PROVIDER=LOG
PUSH_PROVIDER=LOG
JOBS_LOCAL_SCHEDULER_ENABLED=true
```

Z `backend/` uruchom `./mvnw spring-boot:run`, na Windows `.\mvnw.cmd spring-boot:run`. Zmienne z głównego `.env` trzeba przekazać do procesu Java przez terminal lub konfigurację IDE. Zatrzymaj wcześniej backend Compose, jeżeli oba używają portu 8080.

## 4. Konta do pracy

Użytkownik musi istnieć w Firebase Authentication i mieć powiązane konto aplikacyjne w PostgreSQL. Powiązanie wykorzystuje UID zapisany w `identity_link`. Projekt Firebase klienta i wartość `FIREBASE_PROJECT_ID` backendu muszą się zgadzać.

Seed tworzy rekordy aplikacji w PostgreSQL. Konta Firebase i hasła przygotowuje się osobno.

| Konto testowe | Scenariusz |
|---|---|
| `beata.lis@seed.studioforyou.pl` | Administrator w panelu |
| `marek.nowak@seed.studioforyou.pl` | Grafik trenera i treningi personalne |
| `monika.dabrowska@seed.studioforyou.pl` | Własny profil i profil dziecka |
| `karolina.szymanska@seed.studioforyou.pl` | Rola klienta i trenera na jednym koncie |
| `tomasz.lewandowski@seed.studioforyou.pl` | Pakiet personalny, niezgodności i dokumenty |
| `katarzyna.zielinska@seed.studioforyou.pl` | Karnety, rezerwacje i odróbki |

Szczegóły danych zawiera [katalog seeda](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/seed/README.md).

Aby utworzyć własne konto deweloperskie:

1. Utwórz użytkownika w Firebase Authentication projektu dev i odczytaj jego UID.
2. Skopiuj skrypt do kontenera.
3. Uruchom go z danymi użytkownika i wybraną rolą:

```sh
docker compose cp scripts/db/create_dev_account.sql postgres:/tmp/create_dev_account.sql
docker compose exec postgres psql -U YOUR_LOCAL_DB_USER -d zpi_studio -v email=developer@example.com -v firebase_uid=YOUR_FIREBASE_UID -v first_name=Dev -v last_name=User -v roles=ADMIN -f /tmp/create_dev_account.sql
```

`CLIENT` tworzy profil uczestnika, a `TRAINER` lub `ADMIN` profil pracownika. Skrypt jest narzędziem deweloperskim; administracyjną obsługę kont opisuje [panel administratora](Admin-application).

## 5. Panel administratora

Z `web/`:

```sh
npm ci
```

Skopiuj `.env.example.dev` do `.env.dev.local` i `.env.example.staging` do `.env.staging.local`. Dla lokalnego API ustaw `API_PROXY_TARGET=http://localhost:8080`, dla stage rzeczywisty adres backendu.

```sh
npm run dev
```

Otwórz `http://localhost:5173` i zaloguj aktywne konto `ADMIN`. Vite wymaga wolnego portu 5173. Przekazuje ścieżki `/api` i `/actuator` do `API_PROXY_TARGET`.

`npm run dev:staging` wybiera Firebase i proxy stage. `npm run build` tworzy bundle staging w `web/dist/`. Hosting tego bundla musi kierować `/api` do backendu pod tym samym origin.

Po zmianie zależności wykonaj `npm ci` i zrestartuj Vite. Gdy eksport PDF zgłasza brak importu `pdfmake/build/pdfmake.js`, sprawdź `npm ls pdfmake`. Pakiet zawiera potrzebne fonty. Cache Vite można odświeżyć przez `npm run dev -- --force`.

## 6. Aplikacja mobilna

Z `mobile/`:

```sh
flutter pub get
```

Skopiuj `env/example.dev.json` do `env/dev.json` i `env/example.staging.json` do `env/staging.json`. Konfiguracja emulatora Androida:

```json
{
  "APP_FLAVOR": "dev",
  "API_BASE_URL": "http://10.0.2.2:8080"
}
```

```sh
flutter devices
flutter run --dart-define-from-file=env/dev.json
```

Dla stage użyj `flutter run --dart-define-from-file=env/staging.json` z `APP_FLAVOR=staging` i rzeczywistym adresem HTTPS.

| Urządzenie | Lokalny adres API |
|---|---|
| Emulator Androida | `http://10.0.2.2:8080` |
| Symulator iOS na komputerze z backendem | `http://localhost:8080` |
| Telefon | Osiągalny z telefonu adres komputera i port 8080 |

`flutter pub get` generuje lokalizacje w `lib/l10n/generated/`. Po zmianie pluginu natywnego przebuduj aplikację. Ping na ekranie logowania sprawdza połączenie z API.

Budowanie iOS wymaga konfiguracji podpisywania w Xcode. Push na iOS wymaga konta Apple Developer, APNs oraz konfiguracji Firebase. Androidowy wariant release korzysta obecnie z klucza debug; wydanie sklepowe wymaga osobnego podpisania.

## Sprawdzenie uruchomienia

1. Ping odpowiada, a healthcheck zwraca `UP`.
2. Administrator otwiera grafik w panelu.
3. Klient i trener otrzymują właściwy kontekst konta.
4. Rodzic przełącza profil na dziecko.
5. Testowa rezerwacja aktualizuje miejsca i saldo właściwego karnetu.

Dalsze scenariusze: [Testy](Testing-and-quality). Diagnostyka: [Utrzymanie](Operations).

## Źródła

- [Compose i wolumeny](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docker-compose.yml), [szablon .env](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.env.example).
- [Konfiguracja backendu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml), [Maven Wrapper](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/.mvn/wrapper/maven-wrapper.properties).
- [Konfiguracja Vite](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/vite.config.ts), [pakiet web](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/package.json).
- [Konfiguracja adresów aplikacji mobilnej](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/app/config/app_config.dart), [szablony środowisk](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/env).
