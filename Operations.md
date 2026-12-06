# Utrzymanie, diagnostyka i odtwarzanie

> Runbook dla stanu kodu `main` [`22b98bc`](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026. Procedury z GCP są instrukcjami operacyjnymi; ich opis nie oznacza, że podczas pisania Wiki wykonano wdrożenie, przywracanie danych lub zmianę ruchu.

## 1. Ustalenie kontekstu incydentu

Zanim zmienisz konfigurację, zapisz środowisko, commit/obraz lub rewizję, czas i strefę, czynność użytkownika, rolę oraz kod błędu API. Dla danych uczestnika wystarczy identyfikator potrzebny do diagnozy; nie przenoś do opisu incydentu tokenów, haseł, plików zdrowotnych ani pełnej treści prywatnej rozmowy.

Sprawdź po kolei:

1. Czy klient dociera do właściwego adresu API?
2. Czy proces API i połączenie z bazą są gotowe?
3. Czy Firebase klienta i backend akceptują ten sam projekt?
4. Czy konto, rola, profil i wymagane zgody dopuszczają operację?
5. Czy zawodzi integracja zewnętrzna albo zadanie okresowe, mimo poprawnego podstawowego HTTP?

`/api/ping` potwierdza odpowiedź aplikacji. `/actuator/health` daje stan dostępnych komponentów zdrowia z ukrytymi szczegółami. Żadne z tych żądań nie sprawdza całego procesu rezerwacji, poprawności historii salda ani dostarczenia push.

## 2. Kontenery i start lokalny

Z katalogu projektu:

```sh
docker compose ps
docker compose logs --tail=200 backend
docker compose logs --tail=100 postgres
```

| Objaw | Najpierw sprawdź | Dalszy krok |
|---|---|---|
| Backend nie wstaje | Log startu: Flyway, datasource, port 8080 | Napraw dokładny błąd; nie resetuj całej bazy w ciemno |
| Błąd hasła PostgreSQL po zmianie `.env` | Czy wolumen pochodzi z poprzedniej konfiguracji? | Zmienna obrazu nie zmienia hasła istniejącego użytkownika; popraw połączenie lub uzgodnij zmianę hasła |
| Konflikt migracji / checksum | Numer, nazwa, baza docelowa i historia Flyway | Nie wykonuj automatycznego `repair` ani nie usuwaj wpisu historii; porównaj wdrożony SQL i kod |
| Puste / stare terminy seeda | Data pierwszego zastosowania przykładu | Przeglądaj odpowiedni tydzień albo użyj osobnej świeżej bazy |
| Brak plików po odtworzeniu DB | Wolumen `backend_files` / bucket GCS | Backup SQL nie zawiera binarnej zawartości załączników |
| Zajęte 5432, 8080 lub 5173 | Proces lub inne lokalne środowisko na porcie | Zwolnij właściwy port albo uzgodnij mapowania i adresy klientów |

`docker compose restart backend` nie buduje nowego kodu. Po zmianie Java/Dockerfile użyj `docker compose up -d --build backend`. To nadal może wykonać nowe migracje przy starcie.

## 3. Klient, logowanie i eksporty

| Objaw | Możliwa przyczyna i sposób sprawdzenia |
|---|---|
| Panel nie łączy się z API | `API_PROXY_TARGET` w pliku właściwego trybu Vite, uruchomiony backend, ścieżki `/api` i `/actuator`; restart Vite po zmianie konfiguracji |
| Vite nie startuje na kolejnym porcie | Repozytorium wymaga dokładnie 5173 przez `strictPort`; serwer celowo kończy pracę przy konflikcie |
| Mobile nie dociera do lokalnego API | Emulator Androida: `10.0.2.2`; fizyczny telefon: osiągalny adres komputera; `localhost` telefonu nie jest laptopem |
| Firebase loguje, ale panel odmawia dostępu | Panel wymaga `ACTIVE` i `ADMIN`; sprawdź odpowiedź `GET /api/v1/me` |
| `401` | Ważność i projekt Firebase ID tokenu, audience/issuer backendu; nie pokazuj wartości tokenu w zgłoszeniu |
| `403 ACCOUNT_NOT_FOUND` | Tożsamość Firebase nie ma powiązanego konta aplikacji; sprawdź mapowanie UID w `identity_link` |
| Inne `403` / brak danych jednego profilu | Rola, uprawnienie, aktywne powiązanie opiekuna/trenera, wybrany profil; samo istnienie konta Firebase nie nadaje dostępu |
| Eksport CSV działa, PDF nie | Uruchom `npm ci` w `web/`, sprawdź `npm ls pdfmake` i restart Vite; błąd brakującego importu nie jest błędem danych raportu |
| Nie ma zmian po dodaniu pluginu mobile | `flutter pub get` i pełna przebudowa; hot reload nie dołącza nowego kodu natywnego |
| Emulator zgłasza brak miejsca / ANR | Wolne miejsce urządzenia i RAM hosta; budowanie Flutter/Gradle obok Dockera i emulatora może wyczerpać pamięć. Sprawdź środowisko oddzielnie od błędu aplikacji |

PDF używa `pdfmake` z fontami dołączonymi do pakietu; w opisanym lockfile jest wersja 0.3.15. Gdy stan zależności i bundla jest aktualny, sprawdź konsolę przeglądarki, żądanie raportu, pobrany plik i ustawienia blokujące okna/pobieranie. Sama sugestia reinstalacji zależności nie wyjaśnia każdego możliwego błędu PDF.

## 4. Powiadomienia i zadania okresowe

Rozdziel trzy etapy: powstanie powiadomienia w bazie, próba dostarczenia oraz to, co rzeczywiście pokazuje system telefonu. Użytkownik może mieć poprawną skrzynkę w aplikacji i jednocześnie wyłączone powiadomienia systemowe.

Sprawdź kolejno:

- Czy typ powiadomienia jest aktywny i jego szablon/reminder ma właściwą konfigurację?
- Czy odbiorca i rola są prawidłowe, a jego preferencja pozwala wysłać push danego typu?
- Czy istnieje aktywne urządzenie z tokenem właściwego projektu Firebase?
- Czy `PUSH_PROVIDER` to `FCM`, a nie `LOG`?
- Czy próba w `notification_delivery` kończy się `SENT`, `FAILED`, `TOKEN_INVALID` lub `NO_DEVICE`?
- Czy telefon pozwala na powiadomienia, a w iOS istnieje token APNs i konfiguracja Apple?

Dispatcher ponawia niedostarczone powiadomienia z okna 12 godzin, gdy rekord jest starszy niż 2 minuty, do 3 nieudanych prób. Wiek rekordu nie jest odstępem od ostatniej próby. Nieprawidłowy token jest unieważniany. Dane kolejki oczekujących są ponownie weryfikowane przed opóźnioną wysyłką, aby nie wysłać nieaktualnej oferty. Szczegóły procesu i preferencji: [Powiadomienia](Notifications).

### Zadanie wywoływane przez Cloud Scheduler

`NotificationJobs.run()` przechodzi przez niezależne części w tej kolejności:

1. Automatyczne odwołanie zajęć z niewystarczającą liczbą zapisów.
2. Automatyczny zapis członków stałych grup na dostępne terminy.
3. Przypomnienia o zajęciach.
4. Przypomnienia o końcu karnetu.
5. Powiadomienia o otwarciu zapisów.
6. Ponowienia dostarczenia.
7. Ponowne przekazanie nieukończonych publikacji zdarzeń starszych niż 2 minuty.

Endpoint zwraca `ranAt`, `classesCancelled`, `remindersCreated` i `deliveriesRetried`. Wyjątek pojedynczej części zostaje zalogowany i nie zatrzymuje reszty. **Odpowiedź HTTP 200 lub zero w liczniku nie dowodzi sukcesu wszystkich części**; sprawdź log `Notification job part failed`.

Na dev Compose włącza ten sam job wewnątrz backendu: pierwszy przebieg po minucie, następne z `fixedDelay` 5 minut. W stage Cloud Scheduler wywołuje `POST /internal/jobs/notifications/run` co 5 minut. Błędne audience, inne konto, brak zweryfikowanego e-maila albo Firebase ID token użytkownika dają odmowę dostępu.

Ręczne ponowienie skonfigurowanego zadania na stage, po ustaleniu potrzeby:

```sh
gcloud scheduler jobs run zpi-notifications-stage --location=europe-central2 --project=PROJECT_ID
```

To wywołuje rzeczywiste reguły biznesowe, nie tylko odczyt: może odwołać zajęcia i zapisać członków grup. Nie jest neutralnym healthcheckiem.

### Wygasanie ofert kolejki

`WaitlistOfferExpiry` ma niezależny timer wewnątrz aplikacji, domyślnie co minutę. Każda obsługa zdarzenia działa we własnej transakcji z blokadą wystąpienia. Operacje nad zajęciami również doganiają wygasłe oferty.

W Cloud Run z minimum 0 instancji timer w procesie nie gwarantuje działania co minutę w czasie bez ruchu. Obecny endpoint schedulera nie wywołuje wprost tego timera. Dla dokładnej punktualności bez żądań potrzebne jest uzgodnione rozszerzenie mechanizmu; obecnej konfiguracji nie opisujemy jako usługi z minutową gwarancją.

## 5. Diagnoza stage

Najpierw odczytaj konfigurację i logi właściwej usługi; zastąp `PROJECT_ID` identyfikatorem środowiska:

```sh
gcloud run services describe zpi-backend-stage --region=europe-central2 --project=PROJECT_ID
gcloud run revisions list --service=zpi-backend-stage --region=europe-central2 --project=PROJECT_ID
gcloud run services logs read zpi-backend-stage --region=europe-central2 --project=PROJECT_ID --limit=100
```

W konsoli sprawdź rewizję z ruchem, log startu i migracji, dostęp do Cloud SQL, wersje sekretów i wykonania Cloud Scheduler. Logi aplikacji i logi żądań mają odrębne znaczenie: błąd klienta `4xx` trzeba odróżnić od wyjątku serwera `5xx`, a zimny start od niedostępnej bazy.

Konfiguracja repozytorium nie tworzy własnego dashboardu, alertów, ustalonego SLO ani alarmu zaległych zdarzeń. Ich brak nie oznacza, że dostawca nie udostępnia metryk; oznacza brak uzgodnionej i zapisanej w projekcie konfiguracji monitorowania.

## 6. Powrót do poprzedniej rewizji

Procedura dotyczy obrazu aplikacji, nie cofania danych:

1. Ustal ostatnią poprawną rewizję i nową rewizję powodującą problem.
2. Oceń zgodność starego kodu z aktualnym schematem. Migracje mogły już się wykonać, nawet jeżeli nowa rewizja nie dostała ruchu.
3. Po akceptacji zmiany przez osobę odpowiedzialną skieruj 100% ruchu na konkretną poprawną rewizję:

```sh
gcloud run services update-traffic zpi-backend-stage --to-revisions=KNOWN_GOOD_REVISION=100 --region=europe-central2 --project=PROJECT_ID
```

4. Sprawdź `/actuator/health`, logowanie, podstawowy odczyt danych i proces będący przyczyną incydentu.
5. Zapisz decyzję i przygotuj naprawę na aktualnym `main`.

Nazwa `KNOWN_GOOD_REVISION` jest placeholderem i musi zostać zastąpiona. `--to-latest` nie wybiera poprzedniej poprawnej wersji. Ruch na starszą rewizję nie cofa Flyway ani rekordów, które zapisano po wdrożeniu. Mechanizm zmiany ruchu opisuje [referencja Google Cloud](https://docs.cloud.google.com/sdk/gcloud/reference/run/services/update-traffic).

## 7. Backup i odtworzenie danych

Terraform włącza backup Cloud SQL oraz point-in-time recovery. Nie definiuje natomiast zaakceptowanego RPO/RTO ani automatycznego ćwiczenia odtworzenia.

Procedura do przygotowania i przećwiczenia dla środowiska:

1. Ustal potrzebny moment danych, czas incydentu i dostępne kopie/logi PITR.
2. Odtwórz do osobnej instancji/bazy, aby najpierw sprawdzić wynik bez nadpisywania działającego środowiska.
3. Zweryfikuj `flyway_schema_history` i integralność ważnych procesów: rezerwacje, salda i księga, grupy, historie, rozliczenia i wypłaty.
4. Sprawdź zgodność plików w storage i tożsamości Firebase. Te systemy nie są częścią backupu PostgreSQL.
5. Dopiero po zatwierdzeniu wyniku zaplanuj przełączenie aplikacji, spójność zapisów powstałych po wybranym momencie i dostęp użytkowników.
6. Zapisz faktyczny czas odtworzenia i stwierdzone braki, zamiast uznawać samą flagę backupu za wynik testu.

Właściwy wariant PITR zależy od konfiguracji i dostępnych kopii instancji — szczegóły procedury dostawcy: [Cloud SQL PITR](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/pitr).

### Załączniki

Bucket ma wyłączone soft delete. Po zatwierdzeniu usunięcia wiadomości aplikacja oznacza metadata pliku jako usunięte i usuwa zawartość po commit. Gdy fizyczne usunięcie się nie uda, kod zapisuje błąd i może pozostać niedostępny z API osierocony obiekt; nie jest to mechanizm odzyskiwania dla użytkownika.

Odtworzenie starej kopii SQL może przywrócić odwołanie do pliku, którego już nie ma w GCS. Sam backup bazy nie wystarczy do odzyskania takiej wiadomości. W repozytorium nie ma kompletnej, automatycznej polityki kopii i rekonsyliacji załączników.

## Źródła

- [Konfiguracja runtime i health](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml), [ping](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/system/internal/PingController.java).
- [NotificationJobs](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/jobs/NotificationJobs.java), [lokalny scheduler](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/jobs/LocalNotificationScheduler.java), [wygaszanie kolejki](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/WaitlistOfferExpiry.java).
- [Autoryzacja jobów](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/InternalJobsSecurityConfig.java), [próby dostarczeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/notification/NotificationDispatcher.java).
- [Pliki i usuwanie po commit](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/files/internal/JdbcStoredFiles.java), [polityka GCS](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/storage.tf).
- [Cloud SQL i backupy](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/database.tf), [eksport PDF](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/trainerHoursPdf.ts), [logi Cloud Run](https://docs.cloud.google.com/run/docs/logging).
