# Procesy między modułami

> Przebiegi opisują `main` [`22b98bc`](https://github.com/studioforyou/zpi-studio/commit/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026 r. Diagramy przedstawiają granice odpowiedzialności i najważniejsze kroki, nie każdą instrukcję SQL.

Punkty wejścia aplikacji i zachowanie ekranów: [Procesy użytkowników](Business-workflows). Semantyka portów: [Kontrakty](Module-contracts). Dane i ograniczenia: [Model bazy](Database-model).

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

Ważne własności:

- Wstawienie rezerwacji przed przypięciem finansowania jest celowe: klucze obce i blokady karnetu nie powinny tworzyć zakleszczenia dwóch równoległych operacji.
- Karnet z wejściami traci wejście już przy rezerwacji. Późniejsze oznaczenie udziału nie zmniejsza salda drugi raz.
- Aktywne oferty miejsc z kolejki zajmują pojemność. Ich wygaśnięcie jest rozpatrywane przed wpuszczeniem osoby spoza kolejki.
- Błąd finansowania wycofuje również nową rezerwację. Nie pozostaje zwykłe „nieopłacone miejsce” jako przypadkowy skutek połowy operacji.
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

Kolejka jest uporządkowana przez `(created_at, id)`. Osoba, która w danej chwili nie spełnia warunków, jest pomijana i zachowuje pozycję; algorytm nie obiecuje miejsca osobie z nieaktualnym karnetem kosztem reguł uczestnictwa. Potwierdzenie oferty ponownie sprawdza warunki. Wygaśnięcie i odmowa pozwalają przekazać miejsce dalej.

Źródła: [odwołanie rezerwacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/GroupClassBookingService.java), [awans kolejki](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/WaitlistPromotion.java), [wygaszanie ofert](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/WaitlistOfferExpiry.java).

## 3. Zmiana albo odwołanie terminu przez studio

Zmiana godziny, sali i prowadzącego jest operacją grafiku z wersją terminu i kontrolą konfliktów. `ScheduleLocks` pobiera posortowane blokady doradcze kadry i sal przed ponownym sprawdzeniem kolizji. Gdy termin jest już zarezerwowany, potrzebne są również skutki w `booking`:

| Zmiana | Skutek |
| --- | --- |
| Przesunięcie terminu | `ScheduleEventChanged` powoduje przesunięcie zapisanych terminów bezpłatnego odwołania o odpowiednią różnicę czasu; nie jest to podmiana całej polityki na dzisiejszą. |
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

Dla automatycznego odwołania zbyt małej grupy osobny koordynator `ClassAutoCancellation` stosuje politykę i może zostać pominięty przez `force_run` terminu lub wyłączenie reguły dla grupy. Nie należy utożsamiać wszystkich przyczyn `ScheduleEventCancelled`: odwołanie przez klienta i zbyt mała liczba uczestników mają własne ścieżki rozliczenia.

Źródła: [zmiana wystąpienia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/OccurrenceChanges.java), [skutki dla rezerwacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/ScheduleChangesForBooking.java), [odwołanie przez studio](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/StudioEventCancellation.java), [rozliczenie w tej samej transakcji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/StudioCancellationSettlement.java).

## 4. Trening personalny: planowanie, obecność i niezgodność

### Utworzenie

`PersonalTrainingPlanningService` koordynuje jeden zapis obejmujący prywatny termin w `scheduling`, rezerwację w `booking`, finansowanie w `membership` i ewentualne rozpoczęcie współpracy klient–trener w `customer`. Doradcza blokada uczestnika serializuje równoległe próby zaplanowania go przez różnych trenerów. Grafik ponownie sprawdza prowadzącego i salę pod własnymi blokadami; kontrolowane są też konflikt planu uczestnika, dokumenty i karnet na dzień zajęć. Podgląd nie zastępuje walidacji przy zapisie.

### Potwierdzenie i rozliczenie udziału

Trener przypisany do terminu może oznaczać obecność od jego początku do 12 godzin po końcu. „Zajęcia odbyły się” uzupełnia nieoznaczone osoby jako obecne, zapisuje potwierdzenie trenera dla personalnego terminu i oznacza go `COMPLETED`. Pierwszy zapis obecności rozlicza zarezerwowane wejście, także przy `ABSENT`; późniejsza korekta obecny/nieobecny nie zwraca wejścia automatycznie. Administrator ma osobną wersjonowaną korektę po rozpoczęciu zajęć, z historią audytu.

Klient nie musi wykonywać osobnego obowiązkowego „potwierdzenia odbycia”. Może zgłosić niezgodność po zakończeniu terminu i potwierdzeniu trenera, do upływu skonfigurowanego okna od tej chwili (domyślnie 24 godziny).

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

Upływ okna bez sporu jest wyliczany w projekcji odczytu; nie wymaga osobnego timera przepisującego każdy rekord `OPEN` na `FINAL`. Decyzja administratora jest trwała i jednorazowa. Przy uznanym sporze sesja nadal jest rozliczona jako wykorzystana, a oddanie wejścia jest osobnym zapisem korekty. Dostępność zwrotu odróbki zależy m.in. od jej terminu ważności; nowej odróbki nie przyznaje się dowolnie dla udziału bez finansowania albo karnetu bez limitu.

### Odwołanie przed zajęciami

Klient otrzymuje konkretny skutek (`MAKEUP_GRANTED`, `MAKEUP_RETURNED`, `ENTRY_FORFEITED` lub `NO_ENTRY`) i potwierdza go z wersją oraz parametrami ważności. Terminowe odwołanie nie gwarantuje odróbki niezależnie od produktu: polityka musi ją dopuszczać i nie może być przekroczony limit. Gdy nie ma już aktywnego udziału w personalnym terminie, grafik może zostać oznaczony jako odwołany.

Źródła: [planowanie personalne](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingPlanningService.java), [obecność](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/AttendanceService.java), [niezgodność i odwołanie klienta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingService.java), [decyzja administratora](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingDisputes.java), [reguły finansowania](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/internal/DefaultPersonalTrainingAccounting.java).

## 5. Stała grupa i automatyczny zapis

Członkostwo jest ważne od `joined_on` do dnia poprzedzającego `left_on`. Dla aktywnej grupy i członka z włączonym `auto_book`, `GroupAutoBooking` wyszukuje terminy w horyzoncie grupy/studia i próbuje rezerwować je na pierwszym uprawnionym karnecie.

- Zmiana grupy, dołączenie lub włączenie automatycznego zapisu powoduje próbę po zatwierdzeniu zmiany. Okresowe wykonanie uzupełnia brakujące miejsca.
- Poszczególne zapisy są wykonywane w osobnych transakcjach. Brak karnetu albo pełne zajęcia jednej osoby nie są dowodem rezerwacji całej grupy.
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

**Odznaczone zajęcia oraz rodzaje inne niż `CLASS`/`PERSONAL_TRAINING` wymagają ręcznej decyzji.** Dotyczy to także konsultacji i warsztatów. Zatwierdzenie urlopu nie oznacza automatycznego odwołania ich ani zapewnienia im zastępcy. Zamknięcie nieobecności zamyka powiązane otwarte zgłoszenia; istniejącego, zatwierdzonego już przydziału nie należy traktować jak oczekującej kandydatury.

Odrzucenie lub wycofanie kandydatury zamyka jej rekord i może utworzyć nowe otwarte zgłoszenie, zamiast usuwać historię. Przesunięcie zajęć poza okres urlopu i odwołanie terminu obsługują odpowiednie synchroniczne reakcje grafiku.

Źródła: [wnioski i decyzje nieobecności](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/staff/internal/StaffTimeOff.java), [plan i zbiorcze decyzje](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/TimeOffSubstitutionPlanning.java), [pojedyncze zastępstwo](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/SubstitutionManagement.java), [kwalifikacja kandydata](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/SubstitutionEligibility.java).

## 7. Zakup karnetu i symulowana płatność

`payments.PassOrderService` sprawdza prawo zakupu dla profilu, akceptację warunków i wybrany początek ważności. Tworzy zamówienie z jedną pozycją i przez `PassPurchases` karnet `PENDING_PAYMENT`. Osobne `payWithMock` blokuje zamówienie, zapisuje symulowaną płatność `MOCK`, oznacza zamówienie jako opłacone i aktywuje lub planuje karnet — w jednej transakcji.

Nie ma w tym przepływie strony operatora, prawdziwego obciążenia konta, potwierdzenia banku ani działającego webhooka. Dane tabeli `payment_webhook_event` nie oznaczają takiej integracji. Ponowna próba opłacenia zamówienia już po zmianie statusu jest odrzucana.

Źródła: [zamówienie i MOCK](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/payments/internal/PassOrderService.java), [kontrakt tworzenia i aktywacji karnetu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/PassPurchases.java).

## 8. Raport godzin a zatwierdzone rozliczenie

Odczyt raportu łączy dane przez kontrakty. `scheduling.ScheduledEvents.findFinishedStaffWork` zwraca zakończone, nieodwołane zajęcia z faktyczną kadrą instancji, także konsultacje. Każda osoba prowadząca lub asystująca dostaje pełen czas tego przydziału. Sam raport nie jest zatwierdzonym zobowiązaniem do wypłaty.

Przy akceptacji rozliczenia `reporting` ponownie oblicza zestawienie i porównuje odcisk danych z zaakceptowanym podglądem. Zapisuje nagłówek pracownika/miesiąca oraz pierwszą rewizję: kwotę ustaloną ręcznie, wybór uwzględnienia niepotwierdzonych godzin, snapshot raportu i autora. Późniejsze zmiany grafiku nie nadpisują tego snapshotu.

Korekta dopisuje rewizję. Rejestracja wypłaty dopisuje pozycję ewidencji; jej wycofanie dopisuje pozycję odwracającą. Blokada nagłówka i `version` chronią równoległe decyzje, a `operationId` pozwala rozpoznać zgodne powtórzenie żądania. Nie można wypłacić więcej niż pozostała kwota ani skorygować należności poniżej już zarejestrowanych wypłat. Nowy snapshot może być świadomie pobrany przy korekcie; sama korekta kwoty nie musi zmieniać pierwotnego zestawienia.

**Zapis wypłaty nie wysyła pieniędzy.** Nie jest to integracja księgowa ani naliczanie podatków. Ewidencja i wydruk pomagają administratorowi udokumentować ustalenia i wykonane płatności.

Źródła: [godziny z przydziałów terminu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/ScheduledEvents.java), [raport godzin](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerHoursReport.java), [akceptacje, korekty i wypłaty](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerSettlements.java), [trwała ewidencja](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerSettlementStore.java).

## Weryfikacja procesów

Źródłem przypadków regresyjnych są [testy backendu](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend): rezerwacje/kolejki, obecność, odwołania personalne, spory, automatyczne grupy, nieobecności i zastępstwa, raporty i rozliczenia mają odrębne testy. Opis tych scenariuszy nie jest deklaracją, że w ramach pisania dokumentacji wykonano wszystkie testy lub akceptację na prawdziwym urządzeniu. Polecenia i aktualny zakres weryfikacji: [Testy i jakość](Testing-and-quality).
