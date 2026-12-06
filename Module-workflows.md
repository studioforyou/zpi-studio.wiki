# Procesy między modułami

Operacje studia często obejmują kilka modułów: zapis do grafiku wymaga finansowania, odwołanie zwalnia miejsce, a urlop wpływa na obsadę zajęć. Koordynator procesu wyznacza transakcję i kolejność blokad. Zmiany warunkujące poprawność operacji są wykonywane razem; powiadomienia zwykle powstają po zatwierdzeniu.

Punkty wejścia i zachowanie ekranów opisują [Procesy użytkowników](Business-workflows). Szczegóły współpracy i danych: [Kontrakty](Module-contracts), [Model bazy](Database-model).

## 1. Rezerwacja miejsca finansowanego karnetem lub odróbką

Koordynatorem jest `booking.internal.GroupClassBookingService`. Najpierw sprawdza prawo konta do działania za profil, a następnie blokuje termin przez `GroupClassSchedule`. Kontroluje istniejącą rezerwację, ważne oferty kolejki, politykę zapisów, dostępność miejsca, uczestnika, dokumenty i uprawnienie do finansowania.

```mermaid
sequenceDiagram
    actor U as Klient lub opiekun
    participant B as booking
    participant S as scheduling
    participant M as membership
    participant D as PostgreSQL
    U->>B: Zarezerwuj termin dla profilu
    B->>B: Sprawdzenie uprawnienia do profilu
    B->>S: lock(eventId)
    S->>D: Blokada wiersza terminu
    B->>B: Warunki, miejsca i istniejący udział
    B->>D: INSERT reservation bez finansowania
    alt Karnet
        B->>M: BookingEntitlements.reserve
        M->>D: Blokada karnetu, saldo i ENTRY_RESERVED
    else Odróbka
        B->>M: MakeupEntitlements.reserve
        M->>D: Kontrola ważności, usługi i wykorzystania
    end
    B->>D: Przypięcie finansowania do rezerwacji
    B->>D: Rozwiązanie własnego wpisu kolejki, jeśli istnieje
    D-->>B: Commit wspólnej transakcji
    B-->>U: Rezerwacja i aktualne dane
```

Spójność rezerwacji:

- Wstawienie rezerwacji przed przypięciem finansowania zachowuje kolejność kluczy obcych i blokad karnetu, ograniczając ryzyko zakleszczenia równoległych operacji.
- Karnet z wejściami traci wejście już przy rezerwacji. Późniejsze oznaczenie udziału nie zmniejsza salda drugi raz.
- Aktywne oferty miejsc z kolejki zajmują pojemność. Ich wygaśnięcie jest rozpatrywane przed wpuszczeniem osoby spoza kolejki.
- Błąd finansowania wycofuje nową rezerwację razem ze zmianami salda.
- Oddzielna ścieżka administratora pozwala świadomie zaakceptować wskazane problemy, w tym brak finansowania. Zapis trenera stosuje zwykłe reguły bez takich nadpisań.

Źródła: [rezerwacja](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/GroupClassBookingService.java), [reguły udziału](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/ParticipationRules.java), [rezerwacja przez kadrę](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/StaffBookingService.java).

## 2. Odwołanie miejsca i awans kolejki

Odwołanie grupowej rezerwacji odbywa się w tej samej transakcji co rozliczenie zwolnionego wejścia i zagospodarowanie miejsca przez kolejkę.

1. `booking` odczytuje identyfikator terminu, blokuje termin, a potem rezerwację.
2. Sprawdza wersję i wcześniej zapisane warunki odwołania. Żądanie zawiera zaakceptowany skutek `expectedEntryReturned`; przy jego zmianie backend zwraca `CANCELLATION_CONSEQUENCE_CHANGED`.
3. Rezerwacja staje się anulowana. Użyta odróbka jest oddawana tylko zgodnie z jej bieżącą ważnością i uprawnionym skutkiem.
4. Kolejka otrzymuje wolne miejsce przed zakończeniem transakcji. Zwrot karnetu odwołującej osoby i pobranie z karnetów awansujących osób wykonywane są w kolejności identyfikatorów karnetów.
5. W trybie natychmiastowym pierwsza uprawniona osoba dostaje rezerwację. W trybie oferty miejsce jest trzymane do `offer_expires_at`, nie dłużej niż do zamknięcia zapisów.
6. Powiadomienie o ofercie lub przyznaniu miejsca powstaje po zatwierdzeniu transakcji.

Kolejka jest uporządkowana przez `(created_at, id)`. Osoba, która w danej chwili nie spełnia warunków, jest pomijana i zachowuje pozycję. Miejsce otrzymuje pierwsza osoba spełniająca warunki uczestnictwa i finansowania. Potwierdzenie oferty ponownie sprawdza te warunki. Wygaśnięcie i odmowa pozwalają przekazać miejsce dalej.

Źródła: [odwołanie rezerwacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/GroupClassBookingService.java), [awans kolejki](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/WaitlistPromotion.java), [wygaszanie ofert](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/WaitlistOfferExpiry.java).

## 3. Zmiana albo odwołanie terminu przez studio

Zmiana godziny, sali i prowadzącego jest operacją grafiku z wersją terminu i kontrolą konfliktów. `ScheduleLocks` pobiera posortowane blokady doradcze kadry i sal przed ponownym sprawdzeniem kolizji. Gdy termin jest już zarezerwowany, potrzebne są również skutki w `booking`:

| Zmiana | Skutek |
| --- | --- |
| Przesunięcie terminu | `ScheduleEventChanged` przesuwa zapisane terminy bezpłatnego odwołania o różnicę czasu, zachowując pozostałe warunki rezerwacji. |
| Podniesienie limitu | Nowe wolne miejsca publicznych zajęć są w pierwszej kolejności przekazywane do kolejki. |
| Obniżenie limitu | Liczba już zajętych miejsc, w tym nadal ważnych ofert kolejki, jest sprawdzana pod blokadą terminu. |
| Zmiana sali/prowadzącego | Utrwalana jest historia zmiany i komunikaty dla zainteresowanych uczestników/kadry. |
| Odwołanie przez studio | Rezerwacje i kolejka są zamykane, finansowanie rozliczane przez `booking`, otwarte zastępstwa zamykane. Nie promuje się kolejki odwołanych zajęć. |

```mermaid
sequenceDiagram
    actor A as Administrator
    participant S as scheduling
    participant B as booking
    participant D as PostgreSQL
    participant N as communication
    A->>S: Odwołaj przyszły termin, wersja i powód
    S->>D: Blokada i zapis odwołania
    S->>B: ScheduleEventCancelled, listener synchroniczny
    B->>D: Anulowanie udziałów i zwrot przydziałów
    S->>D: Audyt i publikacja do listenera powiadomień
    D-->>S: Commit
    S-->>A: Wynik operacji
    N->>N: Obsługa zdarzenia po commicie
    N->>N: Powiadomienia i próby push
```

Automatyczne odwołanie zbyt małej grupy prowadzi osobny koordynator `ClassAutoCancellation`. Stosuje politykę minimum uczestników; `force_run` terminu lub wyłączenie reguły dla grupy pomija tę automatyzację. Powód `ScheduleEventCancelled` wskazuje ścieżkę rozliczenia: odwołanie przez studio, klienta i z powodu zbyt małej liczby uczestników mają odrębną obsługę.

Źródła: [zmiana wystąpienia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/OccurrenceChanges.java), [skutki dla rezerwacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/ScheduleChangesForBooking.java), [odwołanie przez studio](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/StudioEventCancellation.java), [rozliczenie w tej samej transakcji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/StudioCancellationSettlement.java).

## 4. Trening personalny: planowanie, obecność i niezgodność

### Utworzenie

`PersonalTrainingPlanningService` koordynuje jedną transakcję obejmującą prywatny termin w `scheduling`, rezerwację w `booking`, finansowanie w `membership` i ewentualne rozpoczęcie współpracy klient-trener w `customer`. Doradcza blokada uczestnika serializuje równoległe próby zaplanowania go przez różnych trenerów. Grafik ponownie sprawdza prowadzącego i salę pod własnymi blokadami; kontrolowane są też konflikt planu uczestnika, dokumenty i karnet na dzień zajęć. Zapis zawsze ponawia walidację, ponieważ dostępność mogła się zmienić od podglądu.

### Potwierdzenie i rozliczenie udziału

Trener przypisany do terminu może oznaczać obecność od jego początku do 12 godzin po końcu. „Zajęcia odbyły się” uzupełnia nieoznaczone osoby jako obecne, zapisuje potwierdzenie trenera dla personalnego terminu i oznacza go `COMPLETED`. Pierwszy zapis obecności rozlicza zarezerwowane wejście, także przy `ABSENT`; późniejsza korekta obecny/nieobecny nie zwraca wejścia automatycznie. Administrator ma osobną wersjonowaną korektę po rozpoczęciu zajęć, z historią audytu.

Po stronie klienta obowiązuje okno zgłoszenia niezgodności zamiast dodatkowego obowiązkowego potwierdzenia. Rozpoczyna się od potwierdzenia trenera, a zgłoszenie jest dostępne po zakończeniu terminu i przed upływem skonfigurowanego czasu, domyślnie 24 godzin.

```mermaid
flowchart TD
    A[Termin i aktywna rezerwacja] --> B[Potwierdzenie trenera]
    B --> C[Otwarte okno niezgodności]
    C -->|Brak zgłoszenia i upływ okna| D[Efektywny stan FINAL]
    C -->|Zgłoszenie klienta| E[DISPUTED i training_dispute OPEN]
    E --> F[Decyzja administratora]
    F --> G[UPHELD: zwrot według finansowania]
    F --> H[UPHELD_MAKEUP: nowa odróbka]
    F --> I[REJECTED: bez zwrotu]
    G --> J[FINAL i zachowana historia decyzji]
    H --> J
    I --> J
```

Po upływie okna projekcja odczytu wylicza efektywny stan `FINAL`, bez okresowego przepisywania każdego rekordu `OPEN`. Decyzja administratora jest trwała i jednorazowa. Przy uznanym sporze sesja pozostaje rozliczona jako wykorzystana, a zwrot wejścia jest osobnym zapisem korekty. Zwrot odróbki wymaga m.in. zachowania jej ważności. Przyznanie nowej odróbki zależy od finansowania i reguł karnetu; udział bez finansowania i karnet bez limitu nie dają dowolnego prawa do jej utworzenia.

### Odwołanie przed zajęciami

Klient otrzymuje konkretny skutek (`MAKEUP_GRANTED`, `MAKEUP_RETURNED`, `ENTRY_FORFEITED` lub `NO_ENTRY`) i potwierdza go z wersją oraz parametrami ważności. Przyznanie odróbki wymaga terminowego odwołania, dopuszczającej je polityki i dostępnego limitu. Brak odpowiedniej polityki może oznaczać `ENTRY_FORFEITED` również przy terminowym odwołaniu. Gdy nie ma już aktywnego udziału w personalnym terminie, grafik może zostać oznaczony jako odwołany.

Źródła: [planowanie personalne](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingPlanningService.java), [obecność](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/AttendanceService.java), [niezgodność i odwołanie klienta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingService.java), [decyzja administratora](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingDisputes.java), [reguły finansowania](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/internal/DefaultPersonalTrainingAccounting.java).

## 5. Stała grupa i automatyczny zapis

Członkostwo jest ważne od `joined_on` do dnia poprzedzającego `left_on`. Dla aktywnej grupy i członka z włączonym `auto_book`, `GroupAutoBooking` wyszukuje terminy w horyzoncie grupy/studia i próbuje rezerwować je na pierwszym uprawnionym karnecie.

- Zmiana grupy, dołączenie lub włączenie automatycznego zapisu powoduje próbę po zatwierdzeniu zmiany. Okresowe wykonanie uzupełnia brakujące miejsca.
- Poszczególne zapisy są wykonywane w osobnych transakcjach. Brak karnetu lub pełne zajęcia powodują pominięcie konkretnego zapisu, zachowując udane rezerwacje pozostałych osób i terminów.
- Anulowanego przez uczestnika miejsca po jego dołączeniu algorytm nie tworzy ponownie przy każdym uruchomieniu.
- Opuszczenie grupy usuwa przyszłe miejsca zapisane jako `GROUP_AUTO` i zwraca ich finansowanie w transakcji zmiany członkostwa. Miejsca zapisane inną ścieżką pozostają.

Źródła: [silnik automatycznych zapisów](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/GroupAutoBookingService.java), [wyzwalacze](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/GroupAutoBookingTriggers.java), [członkostwo i horyzont](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/trainings/TrainingGroups.java).

## 6. Nieobecność i zastępstwa

Nieobecność prowadzi `staff`; operacje jej terminów i zastępstw wykonuje `scheduling` przez interfejs `TimeOffSubstitutions` zadeklarowany w `staff`.

1. Podgląd zwraca zajęcia objęte okresem, ich wersje i możliwość wybrania.
2. Wybór terminów jest zapisywany jako `time_off_substitution`, razem z odznaczonymi pozycjami. Sam wniosek `REQUESTED` nie otwiera jeszcze ofert zastępstw.
3. Administrator zatwierdza nieobecność. Dla zaznaczonych, nadal przyszłych i prowadzonych terminów `CLASS`/`PERSONAL_TRAINING` uruchamiane są zgłoszenia.
4. Trener może zgłosić kandydaturę. Ponownie sprawdzane są kwalifikacje, dostępność i kolizje; oryginalny prowadzący nie może przejąć własnego zastępstwa.
5. Gdy studio wymaga decyzji, zgłoszenie ma stan `CLAIMED` do akceptacji. W przeciwnym razie kwalifikowane przejęcie zmienia przydział od razu. Administrator może też przypisać kandydata i obsłużyć wybrane zajęcia zbiorczo.
6. Przy zapisie decyzji ponownie sprawdzane są wersje nieobecności, terminu i zgłoszenia oraz aktualna dostępność; podgląd kandydata nie jest trwałą rezerwacją jego czasu.

**Odznaczone zajęcia oraz rodzaje inne niż `CLASS`/`PERSONAL_TRAINING` wymagają ręcznej decyzji.** Dotyczy to także konsultacji i warsztatów. Po zatwierdzeniu urlopu pozostają w grafiku do obsługi przez administratora. Zamknięcie nieobecności zamyka powiązane otwarte zgłoszenia; zatwierdzony już przydział zastępcy pozostaje odrębną, wykonaną decyzją.

Odrzucenie lub wycofanie kandydatury zamyka jej rekord i może utworzyć nowe otwarte zgłoszenie, zamiast usuwać historię. Przesunięcie zajęć poza okres urlopu i odwołanie terminu obsługują odpowiednie synchroniczne reakcje grafiku.

Źródła: [wnioski i decyzje nieobecności](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/staff/internal/StaffTimeOff.java), [plan i zbiorcze decyzje](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/TimeOffSubstitutionPlanning.java), [pojedyncze zastępstwo](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/SubstitutionManagement.java), [kwalifikacja kandydata](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/SubstitutionEligibility.java).

## 7. Zakup karnetu i symulowana płatność

`payments.internal.PassOrderService` sprawdza prawo zakupu dla profilu, akceptację warunków i wybrany początek ważności. Tworzy zamówienie z jedną pozycją i przez `PassPurchases` karnet `PENDING_PAYMENT`. Osobne `payWithMock` blokuje zamówienie, zapisuje symulowaną płatność `MOCK`, oznacza zamówienie jako opłacone i aktywuje lub planuje karnet - w jednej transakcji.

Płatność `MOCK` symuluje potwierdzenie zakupu bez obciążenia rachunku i komunikacji z bankiem. `payment_webhook_event` jest przygotowaną strukturą pod integrację z operatorem, bez działającej obsługi webhooków. Ponowna próba opłacenia opłaconego zamówienia kończy się `ORDER_NOT_PAYABLE`.

Źródła: [zamówienie i MOCK](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/payments/internal/PassOrderService.java), [kontrakt tworzenia i aktywacji karnetu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/PassPurchases.java).

## 8. Raport godzin a zatwierdzone rozliczenie

Raport pobiera dane przez kontrakty odczytu. `scheduling.ScheduledEvents.findFinishedStaffWork` zwraca zakończone, nieodwołane zajęcia z faktyczną kadrą instancji, także konsultacje. Każda osoba prowadząca lub asystująca otrzymuje pełen czas tego przydziału. Raport pokazuje bieżącą podstawę godzinową; zobowiązanie do wypłaty powstaje w osobnym zatwierdzonym rozliczeniu.

Przy akceptacji rozliczenia `reporting` ponownie oblicza zestawienie i porównuje odcisk danych z zaakceptowanym podglądem. Zapisuje nagłówek pracownika/miesiąca oraz pierwszą rewizję: kwotę ustaloną ręcznie, wybór uwzględnienia niepotwierdzonych godzin, snapshot raportu i autora. Późniejsze zmiany grafiku nie nadpisują tego snapshotu.

Korekta dopisuje rewizję. Rejestracja wypłaty dopisuje pozycję ewidencji; jej wycofanie dopisuje pozycję odwracającą. Blokada nagłówka i `version` chronią równoległe decyzje, a `operationId` pozwala rozpoznać zgodne powtórzenie żądania. Nie można wypłacić więcej niż pozostała kwota ani skorygować należności poniżej już zarejestrowanych wypłat. Nowy snapshot może być świadomie pobrany przy korekcie; sama korekta kwoty nie musi zmieniać pierwotnego zestawienia.

**Wypłata jest zapisem ewidencyjnym wykonanej płatności.** Ewidencja i wydruk dokumentują ustalenia administratora z pracownikiem. Przelew, naliczenie podatków i księgowanie odbywają się poza aplikacją.

Źródła: [godziny z przydziałów terminu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/ScheduledEvents.java), [raport godzin](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerHoursReport.java), [akceptacje, korekty i wypłaty](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerSettlements.java), [trwała ewidencja](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerSettlementStore.java).

## Weryfikacja procesów

[Testy backendu](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend) obejmują odrębne scenariusze rezerwacji i kolejek, obecności, odwołań personalnych, sporów, automatycznych zapisów grup, nieobecności i zastępstw oraz raportów i rozliczeń. Sprawdzają reguły procesu, skutki błędów i wybrane przypadki współbieżności. Zakres kontroli i polecenia: [Testy i jakość](Testing-and-quality).
