# Utrzymanie i diagnostyka

## Rozpoznanie problemu

Zapisz środowisko, rewizję aplikacji, czas i strefę, czynność użytkownika, rolę oraz kod błędu API. Do zgłoszenia dołącz identyfikatory potrzebne do odszukania operacji. Tokeny, hasła, pliki zdrowotne i treść prywatnych rozmów pozostaw poza zgłoszeniem.

Sprawdź kolejno:

1. Adres API i połączenie z klienta.
2. Stan backendu i połączenie z bazą.
3. Projekt Firebase po obu stronach.
4. Status konta, rolę i dostęp do wybranego profilu.
5. Log integracji lub zadania, które wykonuje daną operację.

`/api/ping` sprawdza odpowiedź aplikacji. `/actuator/health` podaje stan jej komponentów. Po naprawie wykonaj również proces, który zgłosił użytkownik, np. rezerwację, eksport albo wysyłkę wiadomości.

## Backend i baza lokalna

Z katalogu projektu:

```sh
docker compose ps
docker compose logs --tail=200 backend
docker compose logs --tail=100 postgres
```

| Objaw | Sprawdzenie i naprawa |
|---|---|
| Backend nie startuje | Odszukaj pierwszy błąd startu: połączenie z bazą, Flyway albo zajęty port 8080. |
| Hasło PostgreSQL przestało działać po zmianie `.env` | Istniejący wolumen zachowuje użytkownika i jego hasło. Zmiana `LOCAL_DB_PASSWORD` nie zmienia hasła w bazie; uzgodnij dane połączenia. |
| Flyway zgłasza numer lub checksum | Porównaj pliki z `flyway_schema_history` i wdrożoną wersją. Zastosowaną migrację pozostaw bez zmian; naprawę wprowadź kolejną migracją. |
| Przykładowe zajęcia mają stare daty | Seed zachowuje dane utworzone przy pierwszym wykonaniu. Otwórz odpowiedni tydzień albo przygotuj osobną świeżą bazę. |
| Po odtworzeniu bazy brakuje załączników | Sprawdź wolumen `backend_files` lub obiekty GCS. Zawartość plików jest przechowywana oddzielnie od SQL. |
| Zajęte 5432, 8080 lub 5173 | Sprawdź drugie środowisko lub proces korzystający z portu; dopasuj mapowania i adresy klientów. |

`docker compose restart backend` uruchamia ponownie istniejący obraz. Po zmianie kodu użyj:

```sh
docker compose up -d --build backend
```

Przy starcie backend wykonuje oczekujące migracje. Instrukcje przeglądu i kopii bazy: [Baza danych](Database-instructions).

## Klienci, logowanie i PDF

| Objaw | Sprawdzenie i naprawa |
|---|---|
| Panel nie łączy się z API | Sprawdź `API_PROXY_TARGET` w pliku wybranego trybu Vite i uruchomiony backend. Zrestartuj Vite po zmianie konfiguracji. |
| Vite kończy start przy zajętym porcie | `strictPort` wymaga portu 5173. Zatrzymaj poprzedni proces korzystający z tego portu. |
| Mobile nie dociera do lokalnego API | Emulator Androida używa `10.0.2.2`; telefon potrzebuje osiągalnego adresu komputera. `localhost` telefonu oznacza sam telefon. |
| Firebase loguje, ale panel odmawia dostępu | `GET /api/v1/me` musi zwrócić konto `ACTIVE` z rolą `ADMIN`. |
| `401` | Sprawdź ważność tokenu Firebase oraz zgodność projektu, audience i issuer z backendem. |
| `403 ACCOUNT_NOT_FOUND` | Sprawdź mapowanie UID Firebase w `identity_link`. Użytkownik Firebase potrzebuje konta aplikacyjnego. |
| Inne `403` lub brak danych profilu | Sprawdź rolę, uprawnienie, aktywną relację opiekuna/trenera i wybrany profil. |
| CSV działa, PDF zgłasza brak importu | W `web/` wykonaj `npm ci`, sprawdź `npm ls pdfmake` i zrestartuj Vite. |
| Nowy plugin mobile nie działa po hot reload | Wykonaj `flutter pub get` i pełną przebudowę aplikacji. |
| Emulator zgłasza brak miejsca lub ANR | Sprawdź miejsce urządzenia i RAM komputera. Docker, Gradle i emulator jednocześnie zwiększają zużycie pamięci. |

PDF korzysta z `pdfmake` 0.3.15 i fontów dostarczonych w pakiecie. Jeśli błąd pozostaje po instalacji zależności, sprawdź konsolę przeglądarki, żądanie raportu, pobrany plik i blokowanie pobierania. Cache Vite można odświeżyć przez `npm run dev -- --force`.

## Powiadomienia i zadania

Przy braku powiadomienia sprawdź trzy etapy: rekord w bazie, wynik wysyłki i uprawnienia telefonu.

1. W panelu sprawdź aktywność typu i historię powiadomień.
2. Zweryfikuj odbiorcę, rolę i preferencję kanału.
3. Dla push sprawdź aktywny token urządzenia, projekt Firebase i `PUSH_PROVIDER=FCM`.
4. Odczytaj status próby w `notification_delivery`.
5. Sprawdź uprawnienie systemowe telefonu i konfigurację APNs dla iOS.

`SENT` oznacza przyjęcie przez dostawcę, a odczyt w skrzynce ma osobny stan. Provider `LOG` zapisuje próbę w logu zamiast wysyłać na telefon. Pełny przebieg, statusy i retry opisują [Powiadomienia](Notifications).

### Zadanie schedulera

Cloud Scheduler wywołuje `POST /internal/jobs/notifications/run` co 5 minut. Endpoint wymaga Google OIDC z właściwym audience i zweryfikowanym e-mailem konta schedulera. Lokalnie Compose włącza ten sam job po minucie od startu, następnie z `fixedDelay` 5 minut.

Job wykonuje automatyczne odwołania, zapisy stałych grup, przypomnienia, ponowienia dostarczeń i nieukończonych zdarzeń. Sprawdzaj log `Notification job part failed`: błąd jednej części jest przechwytywany, aby pozostałe mogły się wykonać.

Ręczne uruchomienie na stage:

```sh
gcloud scheduler jobs run zpi-notifications-stage --location=europe-central2 --project=PROJECT_ID
```

To zadanie zmienia dane biznesowe: może odwołać zajęcia i zapisać członków grup.

### Wygasanie ofert kolejki

`WaitlistOfferExpiry` ma osobny timer, domyślnie co minutę. Obsługa oferty działa w transakcji z blokadą terminu. Operacje nad zajęciami również przetwarzają wygasłe oferty.

W Cloud Run skalowanym do zera timer wewnątrz procesu działa tylko przy dostępnej instancji i CPU. Endpoint schedulera nie wywołuje go bezpośrednio. Wygasła oferta jest rozliczana także przy kolejnej operacji nad zajęciami.

## Diagnoza stage

Zastąp `PROJECT_ID` identyfikatorem środowiska:

```sh
gcloud run services describe zpi-backend-stage --region=europe-central2 --project=PROJECT_ID
gcloud run revisions list --service=zpi-backend-stage --region=europe-central2 --project=PROJECT_ID
gcloud run services logs read zpi-backend-stage --region=europe-central2 --project=PROJECT_ID --limit=100
```

W konsoli sprawdź rewizję obsługującą ruch, log startu i migracji, dostęp do Cloud SQL, wersje sekretów i wykonania Cloud Scheduler. Logi żądań pomagają rozróżnić odpowiedzi `4xx` od błędów serwera `5xx`. Log aplikacji wskazuje szczegóły wyjątku.

Cloud Run i Cloud SQL udostępniają metryki w GCP. Własne dashboardy, alerty i progi alarmów wymagają osobnej konfiguracji monitorowania.

## Powrót do poprzedniej rewizji

1. Odszukaj ostatnią poprawną rewizję i rewizję powodującą problem.
2. Sprawdź zgodność starego kodu z aktualnym schematem. Migracje mogły wykonać się już przy starcie nowej rewizji.
3. Skieruj ruch na wybraną poprawną rewizję:

```sh
gcloud run services update-traffic zpi-backend-stage --to-revisions=KNOWN_GOOD_REVISION=100 --region=europe-central2 --project=PROJECT_ID
```

4. Sprawdź healthcheck, logowanie, podstawowy odczyt i proces będący przyczyną incydentu.
5. Zapisz przyczynę zmiany ruchu i przygotuj poprawkę aplikacji.

Zastąp `KNOWN_GOOD_REVISION` pełną nazwą wybranej rewizji. Zmiana ruchu pozostawia aktualny schemat i dane. Flyway rozwija schemat kolejnymi migracjami. Szczegóły polecenia: [Google Cloud update-traffic](https://docs.cloud.google.com/sdk/gcloud/reference/run/services/update-traffic).

## Kopie i odtwarzanie

Cloud SQL ma włączone backupy i point-in-time recovery. Odtworzenie systemu obejmuje osobno bazę, pliki i tożsamości Firebase.

1. Ustal moment danych do odzyskania oraz dostępne kopie i logi PITR.
2. Odtwórz bazę do osobnej instancji i sprawdź wynik.
3. Zweryfikuj `flyway_schema_history` oraz rezerwacje, salda, księgę karnetów, grupy, historie, rozliczenia i wypłaty.
4. Sprawdź odpowiadające pliki w storage oraz tożsamości Firebase.
5. Zaplanuj przełączenie aplikacji i rozstrzygnij zapisy powstałe po wybranym momencie.
6. Zapisz czas odtworzenia i wykryte braki. Wyniki służą do ustalenia wymaganego RPO i RTO środowiska.

Dobór wariantu zależy od kopii dostępnych dla instancji: [Cloud SQL PITR](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/pitr).

### Załączniki

Bucket GCS ma wyłączone soft delete. Usunięcie załącznika oznacza metadane jako usunięte, a po commit fizycznie kasuje zawartość i miniaturę. Błąd kasowania jest logowany; pozostawiony obiekt pozostaje niedostępny przez API i wymaga usunięcia administracyjnego.

Odtworzenie SQL może przywrócić odwołanie do wcześniej skasowanego pliku. Odzyskanie takiego załącznika wymaga oddzielnej kopii storage. Automatyczna rekonsyliacja osieroconych obiektów wymaga osobnego mechanizmu.

## Źródła

- [Konfiguracja runtime i health](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml), [ping](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/system/internal/PingController.java).
- [NotificationJobs](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/jobs/NotificationJobs.java), [lokalny scheduler](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/jobs/LocalNotificationScheduler.java), [wygaszanie kolejki](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/WaitlistOfferExpiry.java).
- [Autoryzacja jobów](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/InternalJobsSecurityConfig.java), [próby dostarczeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/notification/NotificationDispatcher.java).
- [Pliki i usuwanie po commit](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/files/internal/JdbcStoredFiles.java), [polityka GCS](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/storage.tf).
- [Cloud SQL i backupy](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/database.tf), [eksport PDF](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/trainerHoursPdf.ts), [logi Cloud Run](https://docs.cloud.google.com/run/docs/logging).
