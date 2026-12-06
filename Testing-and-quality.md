# Testy i weryfikacja jakości

> Zakres opisany na podstawie `main` [`22b98bc`](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026.

Projekt sprawdza reguły domenowe i dostęp do danych w backendzie, logikę oraz ekrany obu klientów i możliwość zbudowania backendu/panelu. Testy z udawanym Firebase, powiadomieniami i HTTP nie są dowodem dostarczenia push na telefon ani działania całego systemu w chmurze.

## Warstwy kontroli

| Warstwa | Mechanizm | Wykrywany rodzaj problemów |
|---|---|---|
| Struktura backendu | Spring Modulith / ArchUnit | Cykle, użycie wewnętrznych pakietów, nieprawidłowe zależności; osobna reguła `staff` bez zależności od `identity` |
| Logika i HTTP backendu | JUnit, Spring Boot, MockMvc, Mockito | Reguły biznesowe, walidacja, autoryzacja, kody i treść odpowiedzi |
| Persistencja | Testcontainers PostgreSQL 18 + rzeczywiste migracje | Zapytania SQL, ograniczenia, transakcje, aktualizacja sald i historii |
| Kontrakt API | `OpenApiDocsTest` | Obecność ścieżek, operationId, parametrów i schematów odpowiedzi |
| Web | Vitest, Testing Library, jsdom | Interakcje formularzy, stany ekranów, filtrowanie, obliczenia raportów i definicje eksportów |
| Mobile | `flutter test`, testy widgetów i warstwy danych | Przepływy ekranu, mapowanie DTO, stan zależny od konta/profilu i obsługa błędów |
| Spójność narzędzi | formatowanie, lint, analiza statyczna, typecheck | Błędy składni i typów, niekonsekwentne formatowanie, ostrzeżenia analizatorów |
| Weryfikacja ręczna | panel + emulator/urządzenie + backend | Integracja usług, faktyczny rendering, uprawnienia systemowe, pobieranie plików i druk |

`ModuleArchitectureTest` weryfikuje zestaw 18 modułów i `modules.verify()`. To kontrola zależności kodu. Nie udowadnia samodzielnie, że każde zapytanie JDBC odczytuje wyłącznie tabele swojego właściciela; taką zgodność trzeba sprawdzać w review.

## Backend

Wymagane: JDK 21, internet do pierwszego pobrania zależności i działający Docker dla testów Testcontainers. Wrapper z `backend/` pobiera Mavena. Na Windows odpowiednikiem `./mvnw` jest `.\mvnw.cmd`.

```sh
cd backend
./mvnw -B verify
```

Wybrane kontrole można wykonywać oddzielnie:

```sh
./mvnw '-Dtest=ModuleArchitectureTest' test
./mvnw '-Dtest=GroupClassBookingTests,GroupClassWaitlistTests' test
./mvnw '-Dtest=TrainerHoursReportTests,TrainerSettlementsTests' test
./mvnw '-Dtest=OpenApiDocsTest' test
```

Testy kontekstowe korzystają z `TestcontainersConfiguration` i `@ServiceConnection`. Tworzony jest jednorazowy PostgreSQL, a Flyway uruchamia migracje; nie trzeba podawać hasła do lokalnej bazy studia. `BackendApplicationTests` sprawdza m.in. brak oczekujących migracji.

W testach Firebase ma projekt `test-project`, a decoder tokenów i integracje są zastępowane tam, gdzie jest to potrzebne. Scheduler wygaszania ofert kolejki jest wyłączony w konfiguracji testowej, aby test sam ustalał moment przetwarzania. Pliki trafiają do `target/test-files`. Nie należy uruchamiać testów przez wskazanie wspólnej bazy stage.

### Najważniejsze obszary regresji

| Zmiana | Przykładowe testy z repozytorium |
|---|---|
| Logowanie, konto i role | `AuthenticationTests`, `AccessManagementTests`, `AccountManagementTests` |
| Rezerwacje i kolejka | `GroupClassBookingTests`, `GroupClassCancellationTests`, `GroupClassWaitlistTests` |
| Karnety i historia | `CustomerPassTests`, `PassHistoryTests`, `OwnMakeupCreditTests` |
| Powiadomienia i preferencje | `NotificationTests`, `NotificationEventTests`, `NotificationPreferenceTests` |
| Załączniki | `MessageAttachmentTests`, `AttachmentUploadLimitTests`, `AttachmentDownloadServerTests` |
| Stałe grupy | `TrainingGroupTests` |
| Historia wydarzenia | `EventHistoryTest` |
| Raporty i rozliczenia | `TrainerHoursReportTests`, `TrainerSettlementsTests` |

To przykłady testów dobranych do obszaru, a nie deklaracja pełnego pokrycia. Przy zmianie procesu trzeba wybrać także testy sąsiednich modułów i przebieg końcowy w obu klientach.

## Web

Z `web/`:

```sh
npm ci
npm run format:check
npm run lint
npm run typecheck
npm test
npm run build
```

Te polecenia odpowiadają Web CI. `npm ci` odtwarza wersje z `package-lock.json`; samo pobranie zmian Git nie instaluje nowej biblioteki.

Przykład zawężenia testów:

```sh
npm test -- src/test/trainerHours.test.tsx src/test/trainerSettlements.test.tsx src/test/trainerHoursExport.test.ts
```

Testy jsdom sprawdzają logikę i interakcje, ale nie zastępują otwarcia wygenerowanego PDF, oceny wydruku, zachowania przeglądarkowej blokady pobrań/okien ani rzeczywistej komunikacji z Firebase. Kolory, rozmiary i układ na małym ekranie trzeba obejrzeć w przeglądarce.

## Mobile

Z `mobile/`:

```sh
flutter pub get
dart format --output=none --set-exit-if-changed lib test
flutter analyze
flutter test
```

Przykładowo: `flutter test test/features/trainings/class_sheet_test.dart`. Lokalizacje są generowane przy instalacji zależności.

Mobile CI nie uruchamia Android Gradle ani Xcode. Po zmianie pluginu, manifestu, uprawnień, FCM lub kodu natywnego trzeba dodatkowo zbudować właściwy wariant i sprawdzić go na urządzeniu. Debug Androida lokalnie:

```sh
flutter build apk --debug --dart-define-from-file=env/dev.json
```

Testy widgetów mogą pracować z `NoPushMessaging` lub atrapą API. To celowe oddzielenie logiki ekranu od usług zewnętrznych. Działająca atrapa nie potwierdza konfiguracji APNs, tożsamości projektu Firebase, systemowych zezwoleń lub stanu konkretnego urządzenia.

## Minimalny plan akceptacji zintegrowanej

Test wykonuje się na nazwanym środowisku testowym i kontach o znanych rolach. Zapisuje się commit, datę, scenariusz oraz wynik. Osobna baza zachowuje powtarzalność i pozwala nie naruszać danych innej osoby.

| Scenariusz | Warunek / działanie | Oczekiwany wynik |
|---|---|---|
| Logowanie i status | Aktywne konto oraz konto zawieszone / oczekujące | Właściwy dostęp i czytelna odmowa; administrator tylko w panelu |
| Rodzic | Rezerwacja dla dziecka, potem przełączenie profilu | Operacja i saldo dotyczą dziecka, dane innego profilu nie są użyte |
| Rezerwacja | Dwie równoległe próby na ostatnie miejsce | Brak przekroczenia pojemności; aktualny wynik w obu widokach |
| Karnet | Wybór uprawnionego karnetu, anulowanie w/po terminie | Konsekwencja zgodna z zapisaną polityką i historią; brak podwójnego obciążenia |
| Kolejka | Zwolnienie miejsca, oferta z potwierdzeniem i jej wygaśnięcie | Właściwa osoba, termin i dalsze przekazanie; niespełniający warunków nie dostaje miejsca |
| Personalny | Trener potwierdza; klient zgłasza niezgodność w oknie albo go nie kwestionuje | Spójny status i rozliczenie; administrator widzi zgłoszoną sprawę do decyzji; nie ma osobnego wymaganego potwierdzenia klienta |
| Urlop | Wybrane i odznaczone zajęcia, konsultacja | Zastępstwa dla wybranych; pozostałe wyraźnie do decyzji administratora |
| Dokumenty i zdrowie | Wymagana zgoda, brak dostępu trenera do zdrowia | Brak obejścia przez samą zmianę UI; dane są filtrowane na serwerze |
| Komunikacja | Tekst, plik, zdjęcie, opuszczenie rozmowy i usunięcie wiadomości | Poprawny dostęp, metadane i pobranie; brak odczytu cudzego załącznika |
| Powiadomienia | Skrzynka, wyłączony push typu, brak urządzenia, kliknięcie push | Skrzynka pozostaje spójna z preferencjami; poprawny ekran i rola |
| Raporty | Miesiąc, własny zakres, zmiana strefy / granica dnia | Spójne filtry, sumy, dane historyczne i eksport |
| Rozliczenie | Zamrożenie godzin, zmiana grafiku, korekta, wpis wypłaty | Zapisane rozliczenie zachowuje uzgodnioną wersję; historia wypłat i kwot jest czytelna |

Opis konkretnego działania znajduje się w [przepływach biznesowych](Business-workflows), [przepływach modułów](Module-workflows) i [rozliczeniach](Reporting-and-settlements). Testy powinny obejmować powodzenie, odmowę dostępu, błąd walidacji, pusty wynik, utratę połączenia i konflikt wersji tam, gdzie dany przypadek występuje.

## Kontrole dokumentacji i konfiguracji

Podczas przygotowania tej wersji Wiki wykonano lekkie kontrole lokalne na wskazanym commicie:

| Kontrola | Wynik |
|---|---|
| `python scripts/check_db_numbering.py --base origin/main` | Poprawna numeracja: 31 migracji, ostatnia V32; 32 seedy, ostatni 35 |
| `docker compose --env-file .env.example config --quiet` | Konfiguracja Compose daje się zinterpretować |
| `terraform fmt -check -recursive infrastructure` | Poprawne formatowanie konfiguracji |
| Budowanie obrazu backendu z 22b98bc | Sukces pakowania `mvn package -DskipTests`; bez wykonania testów w tym buildzie |
| Nowa, osobna baza i start backendu | Zastosowane migracje do V32; aplikacja wystartowała |
| `GET /v3/api-docs` | Dostępna specyfikacja OpenAPI 3.1.0 |
| Health i anonimowe żądania dostępu | Health 200; `/api/v1/me` i `/api/v1/accounts` bez JWT: 401; wewnętrzny job bez OIDC: 401 |
| Nawigacja Wiki i źródła | 406 wewnętrznych odnośników i 246 odnośników do plików/katalogów źródłowych — wskazane strony i ścieżki istnieją |
| Diagramy Wiki | 14 diagramów przechodzi parsowanie Mermaid; ocenę wyświetlania na GitHubie należy odróżniać od kontroli składni |
| Katalogi API i wymagań | Zgodne z OpenAPI i enumem: 286 operacji, 108 kodów głównych; macierz obejmuje wszystkie 116 issue oznaczonych `story` w badanym backlogu |

Te wyniki **nie oznaczają** zaliczenia pełnej regresji Maven/Vitest/Flutter, integracji obu klientów ani wdrożenia i odtworzenia stage w ramach opracowania dokumentacji. Aktualne wyniki automatycznych przebiegów należy sprawdzić w [GitHub Actions](https://github.com/studioforyou/zpi-studio/actions).

Nie ma w repozytorium zadeklarowanego progu pokrycia, zmierzonego SLA, wyniku testów obciążeniowych ani pełnego automatycznego E2E obu klientów. Zestaw testów i zasady review są mechanizmem kontroli, nie gwarancją braku błędów.

## Źródła

- [Testy backendu](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test), [architektura](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/ModuleArchitectureTest.java), [testy kontraktu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/OpenApiDocsTest.java).
- [Konfiguracja testowa](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/resources/application.properties), [kontener bazy](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/TestcontainersConfiguration.java).
- [Testy web](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/test), [Testy mobile](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/test).
- [Kontrole Actions](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.github/workflows), [DoD](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/DoD.md).
