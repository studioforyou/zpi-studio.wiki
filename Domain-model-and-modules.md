# Model domenowy i pojęcia

StudioForYou obsługuje jedno studio: jego ofertę, uczestników, kadrę, grafik, rezerwacje i rozliczenia. Klient i trener pracują w aplikacji mobilnej, administrator w panelu webowym. Wspólny backend podejmuje decyzje o dostępie, dostępności miejsc i skutkach finansowania zajęć.

## Słownik

| Pojęcie | Znaczenie w projekcie |
| --- | --- |
| Konto (`account`) | Tożsamość z dostępem do systemu. Może mieć kilka ról. Login i hasło obsługuje Firebase Authentication. |
| Profil uczestnika (`customer_profile`) | Osoba korzystająca z zajęć. To do niej przypisujemy karnety, rezerwacje, odróbki, zgody i kartę podopiecznego. Dziecko nie potrzebuje własnego konta. |
| Profil pracownika (`staff_profile`) | Członek kadry. Przydział do terminu wskazuje ten profil, a nie konto ani rolę konta. |
| Opieka (`guardianship`) | Powiązanie profilu dorosłego opiekuna z profilem dziecka. Uprawnienie do działania za dziecko jest sprawdzane na backendzie. |
| Współpraca (`staff_assignment`) | Relacja uczestnika z trenerem, z zakresem, początkiem/końcem oraz osobnym oznaczeniem dostępu do danych zdrowotnych. |
| Usługa (`service_type`) | Rodzaj zajęć w ofercie: kategoria, czas, ograniczenia i zasady wspólne dla jej terminów. |
| Produkt i wariant (`pass_product`, `pass_product_variant`) | Oferta do kupienia oraz konkretny wariant liczby wejść, ważności i ceny. |
| Karnet uczestnika (`customer_pass`) | Uprawnienie przydzielone lub kupione przez uczestnika, z własną ważnością i saldem, utworzone na podstawie oferty katalogowej. |
| Grupa (`training_group`) | Stały skład uczestników usługi. Członkostwo może powodować automatyczne rezerwacje w ustalonym horyzoncie. |
| Seria (`recurrence_series`) | Reguła powtarzania terminów. Przechowuje lokalną godzinę i dni tygodnia, daty obowiązywania i domyślne przydziały. |
| Termin / instancja zajęć (`schedule_event`) | Konkretne zajęcia w określonym czasie. Może należeć do serii i grupy; ma własny status, prowadzących i sale. |
| Rezerwacja (`reservation`) | Udział jednej osoby w jednym terminie, wraz z finansowaniem, warunkami odwołania, obecnością i ewentualnym sporem. |
| Odróbka (`makeup_credit`) | Pojedyncze uprawnienie do odrobienia zajęć, z terminem ważności, źródłowym karnetem i określonym zakresem wykorzystania. |
| Rozliczenie (`trainer_settlement`) | Miesięcznie zatwierdzona kwota i zapisane zestawienie pracy pracownika. Wypłata w systemie oznacza zapis ewidencyjny wykonanej płatności. |

## Konto, uczestnik i pracownik są rozdzieleni

Jedna osoba może być trenerem oraz klientem i używać jednego loginu. Dziecko może mieć profil, karnet i rezerwacje bez loginu; opiekun działa w jego imieniu. Backend sprawdza rolę, uprawnienie do operacji oraz relację z profilem wskazanym przez `profileId`. Dostęp trenera do podopiecznych wynika z przypisanej współpracy i zakresu danej operacji.

```mermaid
erDiagram
    ACCOUNT o|--o| CUSTOMER_PROFILE : account_id
    ACCOUNT ||--o| STAFF_PROFILE : account_id
    ACCOUNT ||--o{ ACCOUNT_ROLE : ma
    CUSTOMER_PROFILE ||--o{ GUARDIANSHIP : guardian_id
    CUSTOMER_PROFILE ||--o{ GUARDIANSHIP : child_id
    CUSTOMER_PROFILE ||--o{ STAFF_ASSIGNMENT : customer_id
    STAFF_PROFILE ||--o{ STAFF_ASSIGNMENT : staff_id
```

Role i uprawnienia należą do `identity`; uczestnicy i opieka do `customer`; profil kadry do `staff`. Szczegóły autoryzacji i informacji zdrowotnych: [Bezpieczeństwo](Security).

## Oferta, uprawnienie i konkretny udział

Katalog określa, co studio sprzedaje. Karnet zapisuje m.in. nazwę produktu, liczbę wejść, zapłaconą kwotę i własne daty ważności. Rezerwacja odwołuje się do konkretnego karnetu albo odróbki. Administrator może osobno potwierdzić zapis bez uprawnienia. Taka rezerwacja pozostaje wyjątkiem bez finansowania karnetem lub odróbką.

```mermaid
erDiagram
    PASS_PRODUCT ||--o{ PASS_PRODUCT_VARIANT : warianty
    PASS_PRODUCT ||--o{ PASS_PRODUCT_SERVICE : pokrywa
    SERVICE_TYPE ||--o{ PASS_PRODUCT_SERVICE : usluga
    CUSTOMER_PROFILE ||--o{ CUSTOMER_PASS : posiada
    PASS_PRODUCT_VARIANT ||--o{ CUSTOMER_PASS : wariant_zakupu
    CUSTOMER_PASS ||--o{ PASS_LEDGER : historia
    CUSTOMER_PASS o|--o{ RESERVATION : customer_pass_id
    MAKEUP_CREDIT o|--o{ RESERVATION : makeup_credit_id
    SCHEDULE_EVENT ||--o{ RESERVATION : udzialy
    CUSTOMER_PROFILE ||--o{ RESERVATION : uczestnik
```

Podczas rezerwacji karnet z wejściami traci jedno dostępne wejście. Późniejsze oznaczenie obecności rozlicza je jako wykorzystane, ale **nie odejmuje go drugi raz**. Karnet bez limitu ma `entries_remaining = null`; nie jest to zerowe saldo. Operacje salda mają równoległy zapis w `pass_ledger`.

Odróbka zachowuje powiązanie ze źródłowym karnetem. Jej termin ważności może wykraczać poza ważność tego karnetu. Wykorzystanie wymaga statusu `AVAILABLE`, zgodnego zakresu usług oraz spełnienia warunków ważności zapisanych w polityce odróbek.

## Grupa, seria i termin

Te trzy obiekty odpowiadają na różne pytania:

- **Grupa:** kto należy do stałego składu i czy ma być zapisywany automatycznie?
- **Seria:** w jakie dni i o jakiej lokalnej godzinie mają powstawać terminy?
- **Termin:** kiedy odbędą się te konkretne zajęcia, w jakiej sali i z kim?

```mermaid
erDiagram
    TRAINING_GROUP ||--o{ GROUP_MEMBERSHIP : sklad
    CUSTOMER_PROFILE ||--o{ GROUP_MEMBERSHIP : czlonek
    SERVICE_TYPE ||--o{ TRAINING_GROUP : rodzaj
    TRAINING_GROUP o|--o{ RECURRENCE_SERIES : harmonogram
    RECURRENCE_SERIES o|--o{ SCHEDULE_EVENT : terminy
    SCHEDULE_EVENT ||--o{ EVENT_STAFF : kadra
    STAFF_PROFILE ||--o{ EVENT_STAFF : pracownik
    SCHEDULE_EVENT ||--o{ EVENT_RESOURCE : sale
    RESOURCE ||--o{ EVENT_RESOURCE : zasob
```

Członkostwo określa skład grupy, a rezerwacje określają udziały w jej poszczególnych terminach. Automatyczny zapis uwzględnia daty członkostwa, włączone `auto_book`, horyzont grupy/studia, zasady uczestnictwa, ważne uprawnienia i już wykonane operacje. Zmiana prowadzącego pojedynczego terminu może pozostawić domyślną obsadę serii bez zmian. `series_original_start` identyfikuje wystąpienie także po przesunięciu jego bieżącej godziny.

Wspólny `schedule_event` reprezentuje `CLASS`, `WORKSHOP`, `PERSONAL_TRAINING`, `CONSULTATION` i `BLOCK`. Konsultacja dla gościa może istnieć bez profilu klienta i rezerwacji. `BLOCK` rezerwuje czas lub salę i jest pomijany w raportowanych godzinach zajęć.

## Statusy, które nie oznaczają tego samego

| Obiekt / pole | Wartości i interpretacja |
| --- | --- |
| Karnet | `PENDING_PAYMENT`, `SCHEDULED`, `ACTIVE`, `SUSPENDED`, `EXPIRED`, `CANCELLED`. Dostępność zależy również od dat i zawieszeń. |
| Termin | `SCHEDULED`, `COMPLETED`, `CANCELLED`. `COMPLETED` oznacza potwierdzenie odbycia; miniony termin może nadal mieć status `SCHEDULED`. |
| Rezerwacja | `ACTIVE` albo `CANCELLED`. Aktywna rezerwacja historycznego terminu może oznaczać obecność lub nieobecność. |
| Obecność | `UNMARKED`, `PRESENT`, `ABSENT`; osobna od statusu rezerwacji. `ABSENT` nie jest odwołaniem. |
| Rozliczenie treningu personalnego | `OPEN`, `DISPUTED`, `FINAL`. To rozliczenie udziału/wejścia, a nie wypłata wynagrodzenia pracownika. |
| Kolejka | Oczekiwanie lub czasowa oferta miejsca; dopiero rezerwacja daje udział. Oferta zajmuje miejsce na czas jej potwierdzenia. |
| Rozliczenie miesięczne | `UNPAID`, `PARTIAL`, `PAID`, wyliczane z zatwierdzonej kwoty i ewidencji wypłat. |

Obecność wynika z oznaczenia udziału, a nie z samej daty terminu. W części raportów brak oznaczenia jest domyślnie liczony jako udział i zarazem ujawniany jako `unmarked`; raport godzin osobno wskazuje terminy bez potwierdzenia `COMPLETED`. Definicje poszczególnych wskaźników: [Raporty i rozliczenia](Reporting-and-settlements).

## Reguły odwołania i potwierdzania

Polityki rezerwacji mają poziomy studio → usługa → grupa → konkretny termin. `null` w polu oznacza dziedziczenie. Rezerwacja zapisuje termin bezpłatnego odwołania oraz istotne flagi warunków. Te zapisane warunki stanowią podstawę późniejszego odwołania; zmiana konfiguracji nie oznacza ich ponownej akceptacji przez uczestnika.

Odwołanie grupowego miejsca zwraca wejście lub rozlicza je jako wykorzystane zgodnie z warunkami rezerwacji. Trening personalny ma osobny model skutków: zależnie od terminu i polityki może przyznać odróbkę, zwrócić wykorzystaną odróbkę albo rozliczyć wejście jako utracone. Backend wylicza skutek, a klient potwierdza go wraz z wersją rezerwacji.

Trener oznacza obecność i potwierdza odbycie treningu. Dla personalnego udziału klient może zgłosić niezgodność w oknie `studio.pt_dispute_window_hours`, domyślnie 24 godziny od potwierdzenia trenera, po zakończeniu terminu. Administrator rozstrzyga spór. Przepływ klienta opiera się na zgłoszeniu niezgodności, bez obowiązkowego dodatkowego potwierdzenia. Pole `client_confirmed_at` pozostaje w schemacie, ale nie steruje tym procesem.

## Dane bieżące, historia i zapisane zestawienia

Stan bieżący, historia operacji i podstawa zatwierdzonych rozliczeń są przechowywane oddzielnie:

| Mechanizm | Do czego służy |
| --- | --- |
| Bieżące rekordy | Aktualny status, saldo, obsada i warunki operacji. |
| `pass_ledger` | Wyjaśnienie zmian wejść i ważności karnetu. |
| `audit_log` | Historia wybranych działań i ich autorów, np. obecności lub zmiany terminu. Nie rejestruje automatycznie każdej kolumny każdej tabeli. |
| `schedule_change_notice` | Zmiana grafiku zapamiętana dla konkretnego odbiorcy, z możliwością zamknięcia komunikatu. |
| `event_publication` | Trwałość dostarczenia zdarzeń do listenerów; nie jest ogólną historią aktywności użytkowników. |
| `trainer_settlement_revision.snapshot` | Zestawienie godzin zapisane przy zatwierdzeniu rozliczenia. Zmiana grafiku nie nadpisuje starej akceptacji. |

Źródłem bieżącego stanu są rekordy domenowe. Dzienniki uzupełniają je historią operacji w zakresie obsługiwanym przez dany moduł. Starsze rekordy, utworzone przed dodaniem audytu, mogą nie mieć kompletnego ciągu zmian.

## Źródła

- [Schemat bazowy V2](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V2__domain_model.sql) oraz [dalsze migracje](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration).
- [Uprawnienia do rezerwacji i rozliczenie wejścia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/BookingEntitlements.java), [implementacja](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/internal/PassBookingEntitlements.java).
- [Stałe grupy i daty członkostwa](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/trainings/TrainingGroups.java).
- [Odwołanie i okno niezgodności treningu personalnego](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingService.java).
- [Oznaczanie obecności](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/AttendanceService.java), [godziny kadry z faktycznych przydziałów](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/ScheduledEvents.java).
- [Utrwalone rozliczenia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerSettlements.java).
