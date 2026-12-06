# Testy i jakość

Zmianę sprawdzamy na trzech poziomach: reguły i dane w backendzie, logika i interakcje klientów oraz pełny przebieg na uruchomionym systemie.

## Strategia

| Warstwa | Narzędzia | Zakres |
|---|---|---|
| Architektura backendu | Spring Modulith, ArchUnit | Moduły, cykle i dostęp do typów |
| Backend i HTTP | JUnit, Spring Boot, MockMvc, Mockito | Reguły, walidacja, autoryzacja i odpowiedzi |
| Persistencja | Testcontainers PostgreSQL 18 | Migracje, SQL, ograniczenia i transakcje |
| Kontrakt API | `OpenApiDocsTest` | Ścieżki, operationId, parametry i schematy |
| Web | Vitest, Testing Library, jsdom | Formularze, stany ekranów, filtry, obliczenia i eksporty |
| Mobile | `flutter test` | Widgety, DTO, stan konta/profilu i błędy API |
| Analiza statyczna | Format, lint, typecheck, `flutter analyze` | Spójność i błędy kodu |
| Integracja | Panel, emulator/telefon i backend | Usługi zewnętrzne, uprawnienia systemowe, pliki i druk |

`ModuleArchitectureTest` sprawdza 18 modułów, `modules.verify()` oraz niezależność `staff` od `identity`. Zapytania SQL i własność tabel sprawdzamy dodatkowo w review.

## Backend

Wymagane są JDK 21 i działający Docker. Z `backend/`:

```sh
./mvnw -B verify
```

W PowerShell użyj `.\mvnw.cmd`. Przykładowe testy wybranego obszaru:

```sh
./mvnw '-Dtest=ModuleArchitectureTest' test
./mvnw '-Dtest=GroupClassBookingTests,GroupClassWaitlistTests' test
./mvnw '-Dtest=TrainerHoursReportTests,TrainerSettlementsTests' test
./mvnw '-Dtest=OpenApiDocsTest' test
```

`TestcontainersConfiguration` i `@ServiceConnection` uruchamiają jednorazową bazę z rzeczywistymi migracjami. Testy korzystają z projektu Firebase `test-project` i zastępują decoder lub integracje atrapami. Timer wygaszania ofert kolejki jest wyłączony, aby test sterował czasem. Pliki testowe trafiają do `target/test-files`.

| Obszar | Przykładowe testy |
|---|---|
| Konta i dostęp | `AuthenticationTests`, `AccessManagementTests`, `AccountManagementTests` |
| Rezerwacje i kolejka | `GroupClassBookingTests`, `GroupClassCancellationTests`, `GroupClassWaitlistTests` |
| Karnety i historia | `CustomerPassTests`, `PassHistoryTests`, `OwnMakeupCreditTests` |
| Powiadomienia | `NotificationTests`, `NotificationEventTests`, `NotificationPreferenceTests` |
| Załączniki | `MessageAttachmentTests`, `AttachmentUploadLimitTests`, `AttachmentDownloadServerTests` |
| Stałe grupy | `TrainingGroupTests` |
| Historia wydarzenia | `EventHistoryTest` |
| Raporty i rozliczenia | `TrainerHoursReportTests`, `TrainerSettlementsTests` |

Przy zmianie procesu uruchom także testy współpracujących modułów, np. po zmianie odwołania zajęć sprawdź księgę karnetu i powiadomienia.

## Panel webowy

Z `web/`:

```sh
npm ci
npm run format:check
npm run lint
npm run typecheck
npm test
npm run build
```

Zawężenie testów raportów i rozliczeń:

```sh
npm test -- src/test/trainerHours.test.tsx src/test/trainerSettlements.test.tsx src/test/trainerHoursExport.test.ts
```

Testy jsdom sprawdzają interakcje i logikę. W przeglądarce sprawdź dodatkowo układ, wygenerowany PDF, druk oraz pobieranie plików.

## Aplikacja mobilna

Z `mobile/`:

```sh
flutter pub get
dart format --output=none --set-exit-if-changed lib test
flutter analyze
flutter test
```

Pojedynczy test: `flutter test test/features/trainings/class_sheet_test.dart`.

Po zmianie pluginu, manifestu, uprawnień lub kodu natywnego wykonaj też build urządzenia:

```sh
flutter build apk --debug --dart-define-from-file=env/dev.json
```

Widgety używają atrap API i `NoPushMessaging`. Dostawę FCM oraz zachowanie po kliknięciu powiadomienia sprawdź na urządzeniu, dla aplikacji otwartej, w tle i uruchamianej z powiadomienia. iOS wymaga konfiguracji APNs.

## Baza i infrastruktura

Z katalogu głównego:

```sh
git fetch origin main
python scripts/check_db_numbering.py --base origin/main
docker compose --env-file .env.example config --quiet
terraform fmt -check -recursive infrastructure
```

Migrację sprawdź na pustej bazie i przy aktualizacji poprzedniej wersji. Dla Terraform wykonaj `terraform validate` po inicjalizacji providerów, a przed zmianą środowiska przejrzyj `terraform plan`.

## Scenariusze integracyjne

Użyj oddzielnej bazy testowej i kont o znanych rolach. Zapisz środowisko, commit, dane wejściowe oraz wynik.

| Scenariusz | Działanie | Oczekiwany wynik |
|---|---|---|
| Dostęp | Logowanie kont aktywnych, zawieszonych i oczekujących | Właściwy dostęp i czytelna odmowa |
| Rodzic | Zapis dziecka i przełączenie profilu | Rezerwacja i saldo właściwego uczestnika |
| Ostatnie miejsce | Równoległe próby rezerwacji | Pojemność zachowana, spójny wynik obu klientów |
| Karnet | Odwołanie w terminie i po terminie | Skutek zgodny z polityką i księgą |
| Kolejka | Zwolnienie, potwierdzenie i wygaśnięcie oferty | Miejsce trafia do właściwej uprawnionej osoby |
| Personalny | Potwierdzenie trenera i zgłoszenie niezgodności | Rozliczenie zgodne ze stanem; sprawa dostępna administratorowi |
| Urlop | Zaznaczone i odznaczone zajęcia oraz konsultacja | Zastępstwa dla wybranych, pozostałe do decyzji administratora |
| Dokumenty i zdrowie | Wymagana zgoda i konto trenera bez uprawnienia | Backend egzekwuje dostęp |
| Rozmowa | Wysłanie i pobranie załącznika, opuszczenie rozmowy | Poprawna widoczność i autoryzacja |
| Powiadomienia | Preferencje kanałów, brak urządzenia, kliknięcie push | Właściwa skrzynka, wynik dostawy i przejście |
| Raport | Miesiąc, własny zakres i granica dnia | Spójne filtry, sumy i eksport |
| Rozliczenie | Potwierdzenie odbycia po zapisaniu podstawy, korekta i wypłata | Zachowana podstawa i historia rozliczenia |

Każdy zmieniony przepływ sprawdź również dla błędów walidacji, odmowy dostępu, pustych danych i przerwanego połączenia. Jeżeli używa wersji obiektu, zasymuluj równoczesną edycję i ponów operację po odświeżeniu.

## Kontrole CI i odbiór zmiany

Backend CI uruchamia numerację, Maven `verify` i build obrazu. Web CI wykonuje format, lint, typecheck, testy i build. Mobile CI wykonuje format, analizę i testy Dart. Szczegóły wyzwalaczy są w [CI/CD](CI-CD-process).

Zmiana jest gotowa do odbioru, gdy:

- realizuje kryteria issue i zachowuje istniejące przepływy;
- przechodzą właściwe testy i kontrole CI;
- integrację sprawdzono na przeznaczonym do tego środowisku;
- migracja działa na danych istniejących i nowej bazie;
- dokumentacja odpowiada zmienionemu zachowaniu;
- zespół zatwierdził review.

W PR-ze podaj wykonane komendy, wynik oraz sposób ręcznego sprawdzenia. Wyniki automatycznych przebiegów są dostępne w [GitHub Actions](https://github.com/studioforyou/zpi-studio/actions).

## Źródła

- [Testy backendu](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test), [architektura](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/ModuleArchitectureTest.java), [testy kontraktu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/OpenApiDocsTest.java).
- [Konfiguracja testowa](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/resources/application.properties), [kontener bazy](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/TestcontainersConfiguration.java).
- [Testy web](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/test), [Testy mobile](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/test).
- [Kontrole Actions](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.github/workflows), [DoD](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/DoD.md).
