# Raportowanie i rozliczenia

Raporty pomagają kontrolować działalność studia i przygotowywać miesięczne rozliczenia pracy. **Raport godzin** odczytuje bieżący grafik. **Rozliczenie** zachowuje zatwierdzoną podstawę i uzgodnioną kwotę. **Wpis wypłaty** rejestruje płatność wykonaną poza aplikacją.

Administrator otwiera te funkcje w **Statystykach**. Wszystkie operacje raportów godzin i rozliczeń wymagają roli `ADMIN`.

## Raporty w panelu

| Zakładka | Zakres | Reguła interpretacji |
| --- | --- | --- |
| Przegląd | Główne miary działalności i przejścia do szczegółów. | Poszczególne raporty mają własne filtry. |
| Frekwencja | Uczestnictwo i wykorzystanie miejsc na rozpoczętych zajęciach grupowych i warsztatach. | Nieoznaczeni uczestnicy są liczeni jako obecni, z osobno wykazaną liczbą nieoznaczonych. |
| Losy zapisów | Zapisy, odwołania i ich skutki. | Data rezerwacji i data zajęć są odrębnymi osiami. |
| Godziny instruktorów | Czas zakończonych terminów kadry. | Obejmuje także konsultacje, miesiąc lub własny okres. |
| Rozliczenia | Miesięczne uzgodnienia i historię wypłat. | Podstawa zostaje utrwalona przy zatwierdzeniu. |
| Klienci | Aktywność i nowi uczestnicy, również porównanie okresów. | Raport dotyczy studia; zakres filtrów jest właściwy dla tej zakładki. |
| Nieaktywni klienci | Osoby kwalifikujące się do ponownego kontaktu. | Ocena jest wykonywana na dzisiaj. |
| Sprzedaż | Oferta według zamówień i płatności. | Zakupy klienta korzystają z płatności MOCK. |

Frekwencja i losy zapisów obejmują rozpoczęte, nieodwołane wydarzenia, także trwające. Raport godzin uwzględnia dopiero zakończone terminy. Przy porównywaniu wyników w trakcie dnia trzeba uwzględnić tę różnicę.

## Jak liczymy godziny

`GET /api/v1/reports/trainer-hours` pobiera przypisania kadry z modułu `scheduling`. Podstawą jest czas terminu, niezależnie od liczby obecnych uczestników.

Do raportu wchodzą wydarzenia `CLASS`, `WORKSHOP`, `PERSONAL_TRAINING` i `CONSULTATION`, które:

- zakończyły się najpóźniej w chwili odczytu;
- mają status inny niż `CANCELLED`;
- rozpoczynają się w wybranym okresie dat studia;
- mają przypisanie pracownika do konkretnego wydarzenia.

Blokady `BLOCK`, przyszłe i odwołane terminy oraz konsultacje bez prowadzącego pozostają poza ewidencją godzin.

| Reguła | Sposób liczenia |
| --- | --- |
| Czas terminu | Pełne `endsAt - startsAt` w sekundach, bez zaokrąglania każdego terminu do kwadransów. |
| Dzień pracy | Data rozpoczęcia w strefie studia. Termin przez północ w całości trafia do dnia rozpoczęcia. |
| Zakres dat | Daty od i do są włączne; serwer przelicza je na granice dni w strefie studia. |
| Zmiana czasu | Liczony jest rzeczywisty upływ sekund, również podczas DST. |
| Prowadzenie i asysta | Każdy przypisany pracownik otrzymuje pełny czas terminu. Godzinne zajęcia z prowadzącym i asystentem dają dwie osobogodziny. |
| Kilka sal | Sale są agregowane oddzielnie i nie mnożą czasu pracownika. |
| Zastępstwo | Godziny otrzymuje faktyczna obsada wydarzenia po przypisaniu zastępcy. |
| Potwierdzenie | `confirmed` wynika ze statusu `COMPLETED`. Zakończony termin w innym nieodwołanym stanie jest pokazany bez potwierdzenia. |

Lista zachowuje instruktorów z zerowymi godzinami oraz osoby nieaktywne z historycznymi przypisaniami. Źródłem osób są rola `TRAINER` lub przypisania do wydarzeń. Ewidencja obejmuje pracę z grafiku; dyżury, przerwy i zadania poza terminami wymagają osobnego rozwiązania.

### Przykład

Anna prowadzi 60 minut zajęć z Markiem jako asystentem, a potem 45 minut konsultacji bez potwierdzenia. Oba terminy już się zakończyły.

| Osoba | Prowadzenie | Asysta | Razem | Bez potwierdzenia |
| --- | ---: | ---: | ---: | ---: |
| Anna | 105 min | 0 min | 105 min | 45 min |
| Marek | 0 min | 60 min | 60 min | 0 min |

Łączna praca przypisań wynosi 165 minut, a liczba odrębnych wydarzeń dwa. Filtr „tylko potwierdzone” pomija konsultację w wyniku.

## Korzystanie z raportu godzin

Otwórz **Statystyki → Godziny instruktorów** (`/statistics?tab=hours`).

1. Wybierz miesiąc strzałkami lub polem miesiąca. Domyślnie otwiera się bieżący miesiąc według daty studia.
2. Dla innego zakresu włącz **Własny okres** i podaj daty od i do. Limit wynosi 731 dni włącznie.
3. Ustaw pracownika, rodzaj wydarzenia i ewentualnie „tylko potwierdzone”.
4. Otwórz osobę, aby zobaczyć konkretne terminy, prowadzenie, asystę i czas bez potwierdzenia.

Filtry zapisują się w adresie jako `hoursMonth`, `hoursRange`, `hoursFrom`, `hoursTo`, `hoursKind`, `hoursStaff` i `hoursConfirmed`. Link może odtworzyć miesiąc lub własny okres. Podczas pobierania kolejnego wyniku poprzedni może pozostać widoczny jako nieaktualny.

## Miesięczny eksport godzin

Przycisk eksportu otwiera konfigurator **pełnego miesiąca i osoby**. Można przygotować indywidualną ewidencję albo zestawienie całej kadry jako PDF, CSV lub wydruk.

Konfigurator ma własny zakres: pobiera wybrany miesiąc, wszystkie obsługiwane rodzaje wydarzeń oraz czas z potwierdzeniem i bez niego. Filtry rodzaju, potwierdzenia i własnego okresu z głównego ekranu dotyczą podglądu; zakres dokumentu ustala się w konfiguratorze eksportu.

| Dokument | Zawartość |
| --- | --- |
| Indywidualny | Chronologiczne terminy, rola pracownika, czas i potwierdzenie. |
| Zespołowy | Sumy osób, prowadzenie, asysta i czas bez potwierdzenia. |
| CSV | UTF-8 BOM, średnik, przecinek dziesiętny oraz dokładna liczba sekund. Teksty mają ochronę przed interpretacją jako formuły arkusza. |
| PDF i druk | Wspólna definicja, powtarzany nagłówek tabeli, numeracja stron i data wygenerowania. |

Wydruk jest czarno-biały, z jasnymi liniami i tekstem pomocniczym w szarości. Ogranicza to zużycie tuszu. Dokument stanowi zestawienie pomocnicze dla studia i księgowości. Podatki i formalne naliczenie wynagrodzenia pozostają poza aplikacją.

### PDF i druk: zależności

PDF korzysta z `pdfmake@0.3.15` i dołączonych fontów `vfs_fonts`. Pakiet jest importowany dopiero przy eksporcie, dlatego brak zależności może ujawnić się po otwarciu działającego już raportu lub CSV. Po pobraniu zmian w katalogu `web` wykonaj:

```sh
npm ci
npm ls pdfmake
npm run dev -- --force
```

Druk wymaga zgody przeglądarki na otwarcie okna. Przy błędzie sprawdź komunikat przeglądarki, terminal Vite oraz zgodność zależności z lockfile. [Instrukcja uruchomienia](Local-development) opisuje konfigurację środowiska.

## Zapis rozliczenia miesiąca

Otwórz **Statystyki → Rozliczenia** (`/statistics?tab=settlements`). Domyślnie wybrany jest poprzedni miesiąc. Dostępny zakres to lata od 1900 do miesiąca bieżącego. Rozliczenie trwającego miesiąca obejmuje zakończone terminy i jest odpowiednio oznaczone.

1. Wybierz **Nowe rozliczenie** i pracownika. Para osoba i miesiąc ma jedno rozliczenie.
2. Sprawdź podgląd godzin i konkretne terminy.
3. Zdecyduj, czy uwzględnić czas bez potwierdzenia; nowy formularz domyślnie go pomija.
4. Wpisz **łączną kwotę za miesiąc**, opcjonalną uwagę i zatwierdź.

Kwota jest uzgadniana ręcznie, bez automatycznego naliczania stawki godzinowej. Zapis zachowuje raport źródłowy, nazwę studia, autora, czas, walutę i decyzję o niepotwierdzonych godzinach. Pole „Pracownik” wybiera osoby dostępne w raporcie instruktorów; ewidencja innych stanowisk wymaga danych o ich pracy.

### Zapisana podstawa i korekta

```mermaid
flowchart LR
    A[Aktualny grafik] --> B[Podgląd godzin]
    B --> C[Zatwierdzenie kwoty]
    C --> D[Zapisany obraz rozliczenia]
    A --> E[Późniejsza zmiana danych]
    E --> F[Nowy raport bieżący]
    D --> G[Korekta z uzasadnieniem]
    F -. jawne pobranie godzin .-> G
```

Zapisana podstawa pozostaje stała. Jeżeli po zatwierdzeniu zmieni się stan źródłowy, np. trener potwierdzi zakończony termin, raport bieżący pokaże nowe dane. Administrator aktualizuje rozliczenie przez korektę.

Korekta wymaga powodu. Opcja **Pobierz godziny z aktualnego grafiku** zastępuje źródłowy obraz nowym podglądem. Przy wyłączonej opcji administrator zmienia kwotę lub decyzję o niepotwierdzonych godzinach na dotychczasowej podstawie.

Historia zachowuje utworzenie i wszystkie korekty z autorem i czasem. Numer rewizji identyfikuje kolejny zapis tego samego rozliczenia. Waluta pozostaje stała również po zmianie waluty studia.

## Rejestr wypłat

W szczegółach rozliczenia wybierz **Zapisz wypłatę**. Podaj kwotę, datę, metodę (`TRANSFER`, `CASH`, `OTHER`) i opcjonalną notatkę. Aplikacja rejestruje płatność wykonaną poza systemem; przelew bankowy wykonuje studio.

Kwota musi być dodatnia i mieścić się w pozostałej kwocie rozliczenia. Data może być dzisiejsza lub wcześniejsza. Kilka wpisów pozwala zapisać wypłaty częściowe.

| Stan | Znaczenie |
| --- | --- |
| `UNPAID` | Dodatnia uzgodniona kwota bez czynnych wypłat. |
| `PARTIAL` | Czynne wypłaty pokrywają część uzgodnionej kwoty. |
| `PAID` | Suma wypłat jest równa kwocie. Przy kwocie zero panel pokazuje „Bez kwoty do wypłaty”. |

**Wycofaj wpis** dodaje powiązany zapis korygujący z uzasadnieniem. Oryginał pozostaje w historii jako wycofany. Ten sam wpis można wycofać jeden raz. Operacja dotyczy rejestru; ewentualny zwrot pieniędzy organizuje studio.

Kwotę rozliczenia można obniżyć najwyżej do sumy czynnych wypłat. W razie błędnego wpisu należy najpierw skorygować rejestr, a następnie uzgodnienie.

## Integralność zapisu

Moduł `reporting` przechowuje rozliczenia w tabelach wprowadzonych przez `V32__trainer_settlements.sql`:

| Tabela | Odpowiedzialność |
| --- | --- |
| `trainer_settlement` | Nagłówek osoby i miesiąca, waluta i wersja. |
| `trainer_settlement_revision` | Niezmienne zatwierdzenia i korekty: kwota, wybór niepotwierdzonych godzin, `snapshot JSONB`, fingerprint, powód i autor. |
| `trainer_payout` | Dopisywane wypłaty i wycofania powiązane z oryginalnym wpisem. |

| Mechanizm | Ochrona |
| --- | --- |
| `UNIQUE (staff_id, month)` | Jedno rozliczenie osoby na miesiąc. |
| Fingerprint SHA-256 podglądu | `SETTLEMENT_SOURCE_CHANGED` wymaga odświeżenia, gdy źródło zmieni się przed zatwierdzeniem. |
| Blokada nagłówka i `version` | `VERSION_CONFLICT` chroni przed nadpisaniem równoległej zmiany. |
| `operationId` | Ponowienie tej samej operacji zachowuje jeden zapis. Inna treść z tym samym ID daje `SETTLEMENT_OPERATION_CONFLICT`. |
| `amountMinor` i wartości dziesiętne w bazie | Kwota zachowuje całkowite jednostki podrzędne, z kontrolą precyzji. |
| `REPEATABLE_READ` przy eksporcie | Zestaw zapisanych rozliczeń pochodzi ze spójnego odczytu. |

Schemat i migracje opisują [Model bazy](Database-model) oraz [Instrukcje bazy danych](Database-instructions).

## API

| Metoda i ścieżka | Zastosowanie |
| --- | --- |
| `GET /api/v1/reports/trainer-hours` | Bieżące godziny z datami i filtrami. |
| `GET /api/v1/trainer-settlements?month=YYYY-MM` | Lista rozliczeń miesiąca. |
| `GET /api/v1/trainer-settlements/preview` | Podgląd dla miesiąca i pracownika. |
| `POST /api/v1/trainer-settlements` | Zatwierdzenie rozliczenia. |
| `GET /api/v1/trainer-settlements/{id}` | Rozliczenie, rewizje i wypłaty. |
| `GET /api/v1/trainer-settlements/{id}/preview` | Aktualne godziny do korekty, w walucie rozliczenia. |
| `POST /api/v1/trainer-settlements/{id}/revisions` | Korekta. |
| `POST /api/v1/trainer-settlements/{id}/payouts` | Zapis wykonanej wypłaty. |
| `POST /api/v1/trainer-settlements/{id}/payouts/{payoutId}/reversal` | Wycofanie wpisu wypłaty. |
| `GET /api/v1/trainer-settlements/export?month=YYYY-MM` | Spójne dane rozliczeń do pliku generowanego w panelu. |

Schematy DTO są dostępne w OpenAPI. [Konwencje API](API-Convention) opisują format żądań, odpowiedzi i błędów.

## Testy obszaru

Testy backendu obejmują prowadzenie i asystę, wiele sal, konsultacje, zastępców, niepotwierdzone terminy, zakresy nocne i DST. Dla rozliczeń sprawdzają zachowanie podstawy, korekty, waluty, częściowe wypłaty, nadpłatę, wycofania, idempotencję i współbieżność.

Testy web obejmują filtry, miesiące i własny okres, formularze rozliczeń, konflikty oraz definicję PDF i CSV. Komendy i zasady uruchamiania znajdują się w [strategii testowania](Testing-and-quality).

## Źródła implementacji

- [Raport godzin](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerHoursReport.java), [źródłowe przypisania wydarzeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/ScheduledEvents.java), [granice okresu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/ReportPeriod.java).
- [Logika rozliczeń i wypłat](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerSettlements.java), [kontroler](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerSettlementsController.java), [migracja V32](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V32__trainer_settlements.sql).
- [Widok godzin](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/TrainerHoursPanel.tsx), [konfigurator eksportu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/TrainerHoursExportModal.tsx), [formularz rozliczenia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/TrainerSettlementForm.tsx).
- [PDF i fonty](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/trainerHoursPdf.ts), [CSV i zabezpieczenie komórek](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/trainerHoursExport.ts), [eksport rozliczeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/trainerSettlementsExport.ts).
- [Testy godzin](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/TrainerHoursReportTests.java), [testy rozliczeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/TrainerSettlementsTests.java), [testy eksportu web](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/test/trainerHoursExport.test.ts).
