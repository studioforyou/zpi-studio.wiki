# Uruchomienie projektu od zera

> Stan: `main`, [`22b98bc`](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026. Komendy uruchamia się z katalogu wskazanego w danym kroku. Wartości `YOUR_…` trzeba zastąpić własnymi.

Ta instrukcja prowadzi od pobrania kodu do działającego backendu, panelu administratora i aplikacji mobilnej. Dane biznesowe można utrzymywać w lokalnym PostgreSQL z lokalnym backendem. Logowanie nadal wymaga połączenia z Firebase Authentication projektu dev; dostęp administracyjny do infrastruktury GCP jest potrzebny przy jej konfiguracji i utrzymaniu lub pracy ze stage.

## 1. Narzędzia

| Obszar | Wersja przyjęta w projekcie | Kiedy jest potrzebny |
|---|---|---|
| Git | narzędzie dostępne w terminalu | Pobranie repozytorium i aktualizacje |
| Docker z Compose v2 | działający silnik Docker; tryb kontenerów Linux na Windows | Baza i backend w kontenerach, testy Testcontainers |
| Java | 21 | Backend uruchamiany bezpośrednio i testy Maven; zbędna na hoście przy samym Compose |
| Maven | wrapper w `backend/` pobiera 3.9.16 | Nie trzeba instalować własnego Mavena |
| Node.js | 24, według `web/.nvmrc` | Panel; deklarowany zakres pakietu to `^20.19.0 || >=22.12.0` |
| Flutter / Dart | 3.47.7 stable / 3.13.5, jak w Mobile CI | Aplikacja mobilna i testy |
| Android SDK i emulator lub telefon | instalacja obsługiwana przez użyty Flutter i Android Studio | Android |
| macOS, Xcode i środowisko iOS | wymagane do lokalnego buildu iOS | iPhone / symulator; Windows nie zbuduje iOS |

Dla Androida sprawdź środowisko poleceniami `flutter doctor` i `flutter devices`. Pierwsze budowanie pobiera zależności Gradle, SDK i narzędzia natywne. Potrzebne są wolne miejsce na dysku i pamięć dla Dockera, emulatora oraz kompilacji.

## 2. Repozytorium i konfiguracja lokalna

```sh
git clone https://github.com/studioforyou/zpi-studio.git
cd zpi-studio
git switch main
git pull --ff-only origin main
```

Skopiuj `.env.example` do `.env`. Na PowerShell służy do tego `Copy-Item .env.example .env`, na macOS/Linux `cp .env.example .env`. Ustaw własne `LOCAL_DB_USER` i `LOCAL_DB_PASSWORD`. Nie zmieniaj nazw zmiennych.

Na początek użyj:

```dotenv
FIREBASE_PROJECT_ID=studioforyou-dev
MAIL_PROVIDER=LOG
PUSH_PROVIDER=LOG
INVITATION_LINK_BASE_URL=http://10.0.2.2:5173/invite
```

Ważna różnica: dostarczony `.env.example` ustawia `PUSH_PROVIDER=FCM`. Powyższe `LOG` jest świadomym wyborem do lokalnego uruchomienia bez wysyłania pushy. Logowanie użytkownika nadal odbywa się w prawdziwym Firebase Authentication projektu dev; nie jest to lokalny emulator Firebase ani wyłączenie uwierzytelniania.

Utwórz katalog `secrets/`, jeżeli jeszcze go nie ma. Do przyjmowania zaproszeń i wysyłki rzeczywistych pushy potrzebny jest klucz właściwego konta serwisowego pod `secrets/firebase-admin.json`. Compose montuje ten katalog tylko do odczytu. Backend inicjalizuje Admin SDK przy użyciu danej funkcji, więc podstawowy start i weryfikacja tokenów użytkownika nie wymagają tego pliku. Zwykła walidacja JWT korzysta z publicznych kluczy Google; operacje administracyjne na użytkownikach i wysyłanie FCM wymagają osobnych uprawnień.

Pliki `.env` i `secrets/` są ignorowane przez Git. Konfiguracje aplikacji Firebase zapisane w repozytorium są publiczną konfiguracją klienta, a nie zamiennikiem klucza Admin SDK.

## 3. PostgreSQL i backend

Z katalogu głównego:

```sh
docker compose up -d --build
docker compose ps
docker compose logs --tail=100 backend
```

Compose czeka na poprawny healthcheck PostgreSQL. Przy starcie backendu Flyway tworzy/aktualizuje schemat, a profil `dev` włącza również testowy seed.

| Dostęp z komputera | Adres / ustawienie |
|---|---|
| API | `http://localhost:8080` |
| Sprawdzenie HTTP | `http://localhost:8080/api/ping` |
| Healthcheck Spring | `http://localhost:8080/actuator/health` |
| Swagger UI | `http://localhost:8080/swagger-ui/index.html` |
| Specyfikacja OpenAPI | `http://localhost:8080/v3/api-docs` |
| PostgreSQL | `localhost:5432`, baza `zpi_studio`, dane z `.env` |

Dokumentacja opisuje port `5432` z aktualnego Compose. Prywatne lokalne konfiguracje używające np. `5433` nie są ustawieniem repozytorium. Zajęty port trzeba zwolnić albo świadomie zmienić jego mapowanie.

Wewnątrz sieci Compose backend łączy się z `postgres:5432`. Nazwa `localhost` wewnątrz kontenera oznacza ten kontener, nie komputer ani bazę. PostgreSQL korzysta z wolumenu `postgres_data` montowanego w `/var/lib/postgresql`, zgodnie z układem obrazu PostgreSQL 18. Załączniki mają osobny wolumen `backend_files`.

`docker compose stop` zatrzymuje usługi; `docker compose down` usuwa kontenery i sieć, zachowując nazwane wolumeny. Usunięcie wolumenów oznacza usunięcie danych — nie jest zwykłym sposobem na odświeżenie testowych terminów. [Instrukcja bazy](Database-instructions) wyjaśnia bezpieczne warianty pracy z osobną bazą.

### Backend w IDE zamiast w kontenerze

Uruchom sam PostgreSQL: `docker compose up -d postgres`. W środowisku procesu Java ustaw:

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

Z `backend/` uruchom `./mvnw spring-boot:run`, na Windows `.\mvnw.cmd spring-boot:run`. Maven/Spring nie wczytują automatycznie głównego pliku Compose `.env`; zmienne trzeba przekazać przez terminal lub konfigurację IDE. Nie uruchamiaj dwóch backendów na tym samym porcie.

## 4. Logowanie i konta do testów

Firebase potwierdza tożsamość. Backend wiąże jego UID z `identity_link` i na podstawie własnej bazy ustala status konta, role, uprawnienia i profile. Token z dev nie będzie działał z backendem stage.

Seed PostgreSQL nie tworzy użytkowników ani haseł w Firebase. Konto z tabel SQL może być gotowe, a logowanie do niego nadal niemożliwe, jeżeli brak odpowiadającego użytkownika Firebase w wybranym projekcie.

Przydatne scenariusze:

| Konto testowe | Zastosowanie |
|---|---|
| `beata.lis@seed.studioforyou.pl` | Administrator w panelu webowym |
| `marek.nowak@seed.studioforyou.pl` | Trener i treningi personalne |
| `monika.dabrowska@seed.studioforyou.pl` | Klient będący rodzicem, własny profil i dziecko |
| `karolina.szymanska@seed.studioforyou.pl` | Trener i klient na jednym koncie |
| `tomasz.lewandowski@seed.studioforyou.pl` | Pakiet personalny, niezgodności i dokumenty |
| `katarzyna.zielinska@seed.studioforyou.pl` | Karnety, rezerwacje i odróbki |

Aktualne warunki przykładów opisuje [katalog seeda](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/seed/README.md). Haseł nie przechowujemy w dokumentacji.

Własne konto deweloperskie: utwórz użytkownika w Firebase Authentication projektu dev, pobierz jego UID, a następnie użyj [`scripts/db/create_dev_account.sql`](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/scripts/db/create_dev_account.sql). Przykład działa w różnych powłokach, bez różnic w przekierowywaniu wejścia:

```sh
docker compose cp scripts/db/create_dev_account.sql postgres:/tmp/create_dev_account.sql
docker compose exec postgres psql -U YOUR_LOCAL_DB_USER -d zpi_studio -v email=developer@example.com -v firebase_uid=YOUR_FIREBASE_UID -v first_name=Dev -v last_name=User -v roles=ADMIN -f /tmp/create_dev_account.sql
```

To narzędzie do bazy deweloperskiej, nie publiczna ścieżka rejestracji. `CLIENT` tworzy profil uczestnika, `TRAINER` lub `ADMIN` profil pracownika. Zmiany uprawnień w działającym studiu wykonuje administrator.

## 5. Panel administratora

Z `web/`:

```sh
npm ci
```

Skopiuj `.env.example.dev` do `.env.dev.local` oraz `.env.example.staging` do `.env.staging.local`. Dla lokalnego backendu `API_PROXY_TARGET=http://localhost:8080`. Dla stage wstaw rzeczywisty adres z konfiguracji środowiska; `staging.example.com` jest wyłącznie przykładem.

```sh
npm run dev
```

Otwórz `http://localhost:5173` i zaloguj aktywne konto `ADMIN`. Vite korzysta z `127.0.0.1:5173` i `strictPort: true`: zajęty port kończy start błędem, zamiast automatycznie zmieniać adres. Przeglądarka wysyła żądania `/api` i `/actuator` do Vite, które przekazuje je do `API_PROXY_TARGET`.

`npm run dev:staging` wybiera konfigurację Firebase stage i proxy stage. `npm run build` tworzy bundle w trybie staging, ale go nie publikuje. W zbudowanym panelu `API_PROXY_TARGET` już nie działa: hosting musi kierować `/api` do backendu pod tym samym origin.

Po pobraniu zmian zależności ponów `npm ci` i zrestartuj Vite. Dotyczy to m.in. `pdfmake`, używanego do eksportów rozliczeń i godzin. Błąd `Failed to resolve import "pdfmake/build/pdfmake.js"` zwykle oznacza nieuzupełnione zależności. Nie wymaga instalacji systemowego programu do PDF ani ręcznego pobierania czcionek. W razie starego cache uruchom `npm run dev -- --force`.

## 6. Aplikacja mobilna

Z `mobile/`:

```sh
flutter pub get
```

Skopiuj `env/example.dev.json` do `env/dev.json` i `env/example.staging.json` do `env/staging.json`. Dla emulatora Androida ustaw:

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

Dla stage: `flutter run --dart-define-from-file=env/staging.json` z `APP_FLAVOR=staging` i rzeczywistym, wymaganym `API_BASE_URL`.

| Urządzenie | Lokalny adres API |
|---|---|
| Emulator Androida | `http://10.0.2.2:8080` |
| Symulator iOS na komputerze z backendem | `http://localhost:8080` |
| Fizyczny telefon | adres komputera osiągalny z telefonu; właściwa sieć i reguły dostępu |
| Backend stage | publiczny URL HTTPS środowiska |

`flutter pub get` generuje również polskie lokalizacje; pliki `lib/l10n/generated/` nie są wersjonowane. Po dodaniu pluginów natywnych trzeba przebudować aplikację, sam hot reload nie zarejestruje nowego pluginu. Ping na ekranie logowania pomaga rozdzielić problem sieci od problemu logowania.

iOS wymaga osobnego sprawdzenia podpisywania w Xcode. Dostarczony Android release używa obecnie klucza debug — nie jest gotowym podpisaniem wydania sklepowego. Dla FCM na iOS pozostaje otwarte [#238](https://github.com/studioforyou/zpi-studio/issues/238): konfiguracja Apple Developer/APNs i potwierdzenie dostarczania pushy.

## 7. Minimalna kontrola po uruchomieniu

1. `/api/ping` odpowiada, a `/actuator/health` pokazuje `UP`.
2. Panel dopuszcza konto administratora i ładuje grafik.
3. Aplikacja mobilna pobiera role oraz właściwy profil; rodzic może przejść na dziecko.
4. Testowa rezerwacja odświeża dostępne miejsca i saldo właściwego karnetu.
5. Przy `PUSH_PROVIDER=LOG` sprawdzasz skrzynkę w aplikacji i log backendu; nie oczekujesz powiadomienia systemowego telefonu.

Pełne scenariusze i bramki jakości: [Testy](Testing-and-quality). Problemy z uruchomieniem: [Utrzymanie i diagnostyka](Operations).

## Źródła

- [Compose i wolumeny](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docker-compose.yml), [szablon .env](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.env.example).
- [Konfiguracja backendu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml), [Maven Wrapper](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/.mvn/wrapper/maven-wrapper.properties).
- [Konfiguracja Vite](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/vite.config.ts), [pakiet web](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/package.json).
- [Konfiguracja adresów aplikacji mobilnej](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/app/config/app_config.dart), [szablony środowisk](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/env).
