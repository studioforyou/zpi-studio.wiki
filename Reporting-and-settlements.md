# Raportowanie i rozliczenia

Raporty pomagają administratorowi ocenić działalność studia i przygotować miesięczne zestawienia pracy. **Raport godzin, zapisane rozliczenie i wpis wypłaty są trzema różnymi rzeczami**: odczytem aktualnego grafiku, zatwierdzonym uzgodnieniem oraz rejestrem wykonanej poza aplikacją płatności.

Zakres jest częścią `main` [`22b98bc`](https://github.com/studioforyou/zpi-studio/commit/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026 r. Obejmuje scalony PR #307 dla #169 i #301. Dostęp wymaga roli `ADMIN`; bieżące strony znajdują się w **Statystyki**, a nie w menu otwartego redesignu web #312.

## Mapa raportów

| Zakładka Statystyk | Co opisuje | Ważne rozróżnienie |
| --- | --- | --- |
| Przegląd | Zestawienie głównych miar i przejścia do szczegółów. | Poszczególne raporty mogą mieć inny zakres filtrów. |
| Frekwencja | Uczestnictwo w rozpoczętych zajęciach grupowych/warsztatach i wykorzystanie miejsc. | Nieoznaczony zapis jest liczony jako obecność, z osobno wykazaną liczbą nieoznaczonych miejsc. |
| Losy zapisów | Zapisy, odwołania i ich konsekwencje. | Data rezerwacji i data zajęć są odrębnymi osiami. |
| Godziny instruktorów | Czas wynikający z zakończonych terminów kadry. | Własny wybór miesiąca/okresu i rodzajów, w tym konsultacje. |
| Rozliczenia | Zapisane miesięczne uzgodnienia i historię wypłat. | To utrwalony stan, nie automatycznie zmieniający się raport godzin. |
| Klienci | Aktywność i nowi uczestnicy w okresie, także porównanie z wcześniejszym okresem. | Dotyczy studia; nie wszystkie filtry wydarzeń zawężają ten raport. |
| Nieaktywni klienci | Osoby kwalifikujące się do ponownego kontaktu. | Ocena na dzisiaj, a nie dowolny historyczny okres. |
| Sprzedaż | Sprzedaż oferty według danych zamówień i płatności. | Obecny proces klienta używa płatności MOCK; wynik nie jest potwierdzeniem rzeczywistego wpływu bankowego. |

Raport frekwencji i losów zapisów używa już rozpoczętych, nieodwołanych wydarzeń, także takich, które jeszcze trwają. Raport godzin czeka na zakończenie terminu. Ta różnica jest zamierzonym kryterium danych i ma znaczenie podczas porównywania liczb w trakcie dnia.

Poniżej opisano dokładniej ewidencję godzin i rozliczenia. Wspólne zasady autoryzacji oraz dat: [API](API-Convention), [bezpieczeństwo](Security), [model danych](Database-model).

## 1. Jak liczymy godziny

`GET /api/v1/reports/trainer-hours` odczytuje terminy poprzez publiczny kontrakt modułu `scheduling`; moduł raportów nie wylicza godzin z obecności kursantów ani z długości członkostwa w grupie.

Do wyniku wchodzą terminy:

- rodzaju `CLASS`, `WORKSHOP`, `PERSONAL_TRAINING` lub `CONSULTATION`;
- które **zakończyły się najpóźniej w chwili odczytu**;
- ze statusem innym niż `CANCELLED`;
- których początek przypada w wybranym okresie dat studia;
- z rzeczywistym przypisaniem pracownika do konkretnego wydarzenia.

Blokada sali/czasu (`BLOCK`), niedokończony termin, odwołane zajęcia oraz konsultacja bez przypisanego prowadzącego nie tworzą czasu pracy w tym raporcie.

| Reguła | Konsekwencja |
| --- | --- |
| Liczony jest pełny czas `endsAt − startsAt` w sekundach. | Brak zaokrąglania każdego terminu do kwadransów; obsługiwane są także sekundy. |
| Dzień wynika z daty rozpoczęcia w strefie studia. | Termin przechodzący przez północ jest w całości przypisany do dnia rozpoczęcia, bez dzielenia na miesiące/dni. |
| Daty od-do są włączne. | Backend zamienia je na półotwarty zakres od początku pierwszego dnia do początku dnia po ostatnim, z uwzględnieniem strefy. |
| Zmiana czasu jest liczona jako rzeczywisty upływ sekund. | Godzina „na zegarze ściennym” podczas DST nie musi odpowiadać 3600 sekundom. |
| Prowadzący i asystent dostają pełen czas swojego przypisania. | Dwie osoby prowadzące ten sam godzinny termin dają dwie osobogodziny, ale nadal jeden odrębny termin w sumie liczby wydarzeń. |
| Sale agregowane są osobno. | Dwie sale przypisane do wydarzenia nie podwajają czasu tej samej osoby. |
| Obowiązuje obsada instancji wydarzenia. | Faktyczny zastępca dostaje godziny; sama oferta lub niezatwierdzone zgłoszenie zastępstwa ich nie przenosi. |
| `confirmed = status wydarzenia COMPLETED`. | Zakończony, lecz nieoznaczony jako odbyty termin jest pokazany jako bez potwierdzenia. |

Raport zachowuje wiersze instruktorów z zerowymi godzinami oraz osoby nieaktywne z historycznymi przypisaniami. Nie zwraca administratora bez zajęć tylko dlatego, że ma konto pracownika.

To ewidencja **z grafiku**, a nie rejestr wejścia pracownika do budynku, czasu dyżuru, przerw czy wykonania pracy poza zajęciami. Spór o wejście uczestnika, zwrot jego karnetu i wynagrodzenie prowadzącego to odrębne procesy.

### Przykład liczenia

W jednym dniu Anna prowadzi 60 minut zajęć z Markiem jako asystentem, a potem samodzielnie 45 minut konsultacji bez potwierdzenia odbycia. Oba terminy już się skończyły i nie zostały odwołane.

| Osoba | Prowadzenie | Asysta | Razem | Bez potwierdzenia |
| --- | ---: | ---: | ---: | ---: |
| Anna | 105 min | 0 min | 105 min | 45 min |
| Marek | 0 min | 60 min | 60 min | 0 min |

Łącznie: 165 minut pracy przypisań i dwa odrębne wydarzenia. Filtr „tylko potwierdzone” usunie konsultację z raportu, nie zmieni jej statusu w bazie.

## 2. Korzystanie z raportu godzin

Otwórz **Statystyki → Godziny instruktorów** (`/statistics?tab=hours`).

- Domyślnie wybierany jest bieżący miesiąc według daty studia; strzałki i wybór miesiąca pozwalają przejść do innych miesięcy.
- **Własny okres** przyjmuje daty od-do. Limit to 731 dni włącznie; odwrócone i niekompletne zakresy są odrzucane.
- Można wybrać jednego instruktora, rodzaj wydarzenia i „tylko potwierdzone”.
- Wynik rozdziela prowadzenie, asystę i czas bez potwierdzenia. Kliknięcie osoby otwiera listę konkretnych terminów.
- Parametry `hoursMonth`, `hoursRange`, `hoursFrom`, `hoursTo`, `hoursKind`, `hoursStaff`, `hoursConfirmed` są w adresie widoku. Stare linki z własnym okresem pozostają rozpoznawane.

Przy zmianie filtrów poprzedni wynik może być chwilowo widoczny jako nieaktualny podczas pobierania następnego. Wyświetlenie takiego wyniku nie jest zatwierdzeniem rozliczenia.

## 3. Miesięczna ewidencja do eksportu

Przycisk eksportu otwiera **osobny konfigurator miesiąca i osoby**. Można przygotować pojedynczą ewidencję lub zestawienie całej kadry jako PDF, CSV albo wydruk.

**Zakres eksportu nie jest kopią bieżących filtrów ekranu 1:1.** Konfigurator ponownie pobiera cały wybrany miesiąc, wszystkie obsługiwane rodzaje wydarzeń, z czasem potwierdzonym i bez potwierdzenia. Przejście z własnego okresu lub ustawienie filtra „tylko potwierdzone” na ekranie nie powoduje automatycznego zastosowania tych filtrów do dokumentu. Zakres weryfikuje się w konfiguratorze i nagłówku wygenerowanego dokumentu.

- Dokument indywidualny zawiera chronologiczną listę terminów, rolę, czas i potwierdzenie.
- Zestawienie zespołu zawiera sumy każdej osoby z rozdzieleniem prowadzenia/asysty i potwierdzenia.
- Raport jest wielostronicowy, ze wspólnym nagłówkiem tabeli, numeracją stron i datą wygenerowania.
- PDF i wydruk korzystają z tej samej definicji. Wydruk wymaga dopuszczenia okna otwieranego przez przeglądarkę.
- Szata jest czarno-biała, bez kolorowych wypełnień, z jasnymi liniami i drugorzędnym tekstem w szarości, aby ograniczyć zużycie tuszu.
- CSV ma UTF-8 BOM, średnik i przecinek dziesiętny oraz dokładną liczbę sekund. Pola tekstowe są zabezpieczane przed interpretacją jako formuły arkusza.

Dokument jest materiałem pomocniczym do dalszego opracowania przez studio/księgowość. Aplikacja nie nadaje mu automatycznie statusu urzędowej listy płac, rachunku ani rozliczenia podatkowego.

### Gdy CSV działa, ale PDF lub druk nie

W katalogu `web` wykonaj:

```sh
npm ci
npm ls pdfmake
npm run dev -- --force
```

W udokumentowanym commicie zależność ma wersję `pdfmake@0.3.15`. Po `npm ci` uruchom serwer ponownie. PDF i fonty `vfs_fonts` są importowane dopiero po kliknięciu eksportu, dlatego brak pakietu może nie przeszkadzać wcześniej w przeglądaniu raportu lub CSV. Nie trzeba instalować dodatkowej aplikacji PDF ani fontów systemowych do samego wygenerowania dokumentu. Jeżeli problem pozostaje, sprawdź komunikat przeglądarki, terminal Vite, blokadę wyskakujących okien i zgodność środowiska z [instrukcją uruchomienia](Local-development).

## 4. Zapis miesięcznego rozliczenia

Otwórz **Statystyki → Rozliczenia** (`/statistics?tab=settlements`). Domyślnie otwiera się poprzedni miesiąc; można wybrać miesiąc bieżący lub wcześniejszy, od roku 1900. Bieżący miesiąc jest oznaczony jako trwający i obejmuje tylko zakończone terminy.

1. Wybierz **Nowe rozliczenie** i osobę. Jedna osoba może mieć jedno rozliczenie w miesiącu.
2. Sprawdź bieżący podgląd godzin i konkretne zajęcia.
3. Zdecyduj, czy doliczyć czas bez potwierdzenia. Domyślnie nowy formularz go pomija.
4. Wpisz **łączną kwotę za miesiąc**, opcjonalną uwagę i zapisz.

Kwota jest uzgadniana ręcznie. Pole nie oznacza stawki godzinowej i nie jest automatycznym iloczynem godzin oraz stawki. Zapis zachowuje raport źródłowy, nazwę studia, autora, czas, walutę oraz decyzję o niepotwierdzonych godzinach.

Etykieta „Pracownik” w UI nie oznacza pełnej ewidencji każdego stanowiska: lista osób wynika z raportu instruktorów, czyli roli `TRAINER` lub historycznych przypisań do wydarzeń. Praca np. recepcji bez terminów w grafiku nie jest tu automatycznie mierzona.

### Raport na żywo a zatwierdzony obraz

```mermaid
flowchart LR
    A[Aktualny grafik] --> B[Podgląd godzin]
    B --> C[Świadome zatwierdzenie kwoty]
    C --> D[Zapisany obraz rozliczenia]
    A --> E[Późniejsze potwierdzenie odbycia]
    E --> F[Nowy raport bieżący]
    D --> G[Korekta z uzasadnieniem]
    F -. jawne pobranie godzin .-> G
```

Późniejsza zmiana danych źródłowych, np. potwierdzenie odbycia zakończonych zajęć, **nie przepisuje zatwierdzonego rozliczenia**. Edycja godziny, sali i kadry jest ograniczona do przyszłych, zaplanowanych terminów; nie służy do poprawiania historycznego czasu pracy. Jeśli trzeba zaktualizować podstawę rozliczenia, administrator zaznacza **Pobierz godziny z aktualnego grafiku** w korekcie i ponownie je sprawdza. Bez tego korekta zmienia kwotę/decyzję na dotychczasowym, zapisanym obrazie. Powód korekty jest obowiązkowy.

Historia pokazuje utworzenie i kolejne korekty z autorem i czasem; numer rewizji jest identyfikatorem technicznym, a nie osobnym miesięcznym rozliczeniem. Waluta rozliczenia pozostaje stała nawet po późniejszej zmianie waluty studia.

## 5. Wpisy wypłat

W szczegółach rozliczenia administrator wybiera **Zapisz wypłatę**. Podaje kwotę, datę, metodę (`TRANSFER`, `CASH`, `OTHER`) i opcjonalną notatkę. **Aplikacja zapisuje informację o wykonanej wypłacie; nie inicjuje przelewu.**

Kwota musi być dodatnia i nie większa od pozostałej kwoty. Data nie może być przyszła. Możliwe jest kilka wypłat częściowych.

| Stan techniczny | Znaczenie w panelu |
| --- | --- |
| `UNPAID` | Do wypłaty: brak czynnych wypłat, dodatnia uzgodniona kwota. |
| `PARTIAL` | Częściowo wypłacone: suma czynnych wypłat jest niższa od uzgodnionej kwoty. |
| `PAID` | Wypłacone: suma jest równa kwocie rozliczenia. Dla uzgodnionej kwoty zero UI pokazuje „Bez kwoty do wypłaty”. |

Błędnego wpisu nie nadpisuje się ani nie usuwa. **Wycofaj wpis** dodaje powiązany zapis korygujący z uzasadnieniem; oryginał pozostaje widoczny jako wycofany. To korekta rejestru, nie zwrot pieniędzy przez bank. Takiego samego wpisu nie można wycofać drugi raz.

Po zapisaniu wypłat nie można obniżyć kwoty rozliczenia poniżej już zarejestrowanej sumy czynnych wypłat. Najpierw trzeba wyjaśnić i poprawić rejestr albo uzgodnienie w dozwolonej kolejności.

## 6. Integralność i model zapisu

Właścicielem jest moduł `reporting`. Migracja `V32__trainer_settlements.sql` wprowadza trzy trwałe tabele:

| Tabela | Co zachowuje |
| --- | --- |
| `trainer_settlement` | Jedno rozliczenie osoby i miesiąca, walutę oraz wersję do kontroli współbieżności. |
| `trainer_settlement_revision` | Niezmieniane zatwierdzenia i korekty: kwotę, wybór niepotwierdzonych godzin, `snapshot JSONB`, fingerprint źródła, powód i autora. |
| `trainer_payout` | Dopisywane wypłaty i wycofania wskazujące oryginalny wpis. |

Ochrona występuje na kilku poziomach:

- `UNIQUE (staff_id, month)` blokuje dwa rozliczenia tej samej osoby za ten sam miesiąc.
- Podgląd ma fingerprint SHA-256. Jeżeli jego źródło zmieni się przed zatwierdzeniem, `SETTLEMENT_SOURCE_CHANGED` wymaga ponownego przeglądu.
- Zmiana blokuje nagłówek rozliczenia i weryfikuje `version`. Stare formularze otrzymują `VERSION_CONFLICT`.
- Każde polecenie ma `operationId`. Bezpieczne ponowienie tej samej operacji nie dopisuje drugi raz wypłaty ani korekty; użycie tego samego ID dla innej treści daje `SETTLEMENT_OPERATION_CONFLICT`.
- Kwoty API są całkowitymi jednostkami najmniejszymi (`amountMinor`); baza używa wartości dziesiętnych. Części jednostki najmniejszej nie są cicho zaokrąglane.
- Eksport zapisanych rozliczeń pobiera spójny obraz danych w transakcji `REPEATABLE_READ`.

Pełny opis schematu i migracji: [Model bazy](Database-model) i [Instrukcje bazy danych](Database-instructions).

## 7. API obszaru

Wszystkie poniższe operacje wymagają `ADMIN`:

| Metoda i ścieżka | Zastosowanie |
| --- | --- |
| `GET /api/v1/reports/trainer-hours` | Bieżący raport z datami i filtrami. |
| `GET /api/v1/trainer-settlements?month=YYYY-MM` | Lista zapisanych rozliczeń miesiąca. |
| `GET /api/v1/trainer-settlements/preview` | Podgląd dla wybranego miesiąca i pracownika. |
| `POST /api/v1/trainer-settlements` | Zatwierdzenie nowego rozliczenia. |
| `GET /api/v1/trainer-settlements/{id}` | Rozliczenie, rewizje i rejestr wypłat. |
| `GET /api/v1/trainer-settlements/{id}/preview` | Aktualne godziny do świadomej korekty w walucie istniejącego rozliczenia. |
| `POST /api/v1/trainer-settlements/{id}/revisions` | Dopisanie korekty. |
| `POST /api/v1/trainer-settlements/{id}/payouts` | Zapis wykonanej wypłaty. |
| `POST /api/v1/trainer-settlements/{id}/payouts/{payoutId}/reversal` | Wycofanie błędnego wpisu. |
| `GET /api/v1/trainer-settlements/export?month=YYYY-MM` | Spójny zestaw danych do eksportu; plik tworzy klient web. |

Aktualne schematy żądań i pól są generowane w OpenAPI; [konwencje API](API-Convention) opisują korzystanie z kontraktu i obsługę błędów.

## 8. Kontrola jakości tego obszaru

Testy backendu pokrywają m.in. rolę prowadzącego/asystenta, wiele sal, konsultacje, niepotwierdzone terminy, zastępców, okres nocny, DST, daty i zakres dostępu; dla rozliczeń: niezmienny obraz, korekty, kwoty i waluty, wypłaty częściowe, nadpłatę, wycofanie wpisu, idempotencję i równoległe wypłaty.

Testy web sprawdzają filtry, miesiące i zakres własny, formularze rozliczeń, konflikty, oraz definicję PDF/CSV. Ich wykonanie i wyniki dla konkretnej wersji trzeba odczytać z CI lub uruchomić według [strategii testowania](Testing-and-quality); sam opis testu nie jest raportem jego wykonania.

## Źródła implementacji

- [Raport godzin](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerHoursReport.java), [źródłowe przypisania wydarzeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/ScheduledEvents.java), [granice okresu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/ReportPeriod.java).
- [Logika rozliczeń i wypłat](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerSettlements.java), [kontroler](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerSettlementsController.java), [migracja V32](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V32__trainer_settlements.sql).
- [Widok godzin](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/TrainerHoursPanel.tsx), [konfigurator eksportu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/TrainerHoursExportModal.tsx), [formularz rozliczenia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/TrainerSettlementForm.tsx).
- [PDF i fonty](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/trainerHoursPdf.ts), [CSV i zabezpieczenie komórek](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/trainerHoursExport.ts), [eksport rozliczeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/statistics/trainerSettlementsExport.ts).
- [Testy godzin](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/TrainerHoursReportTests.java), [testy rozliczeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/TrainerSettlementsTests.java), [testy eksportu web](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/test/trainerHoursExport.test.ts).
