# Kontrakty między modułami

Moduły współpracują wewnątrz backendu przez publiczne typy Javy. Kontrakty określają dostępne operacje, dane i wymagania transakcyjne. REST API udostępnia przypadki użycia klientom mobilnym i panelowi administratora; jego reguły opisują [Konwencje API](API-Convention) i [Kody błędów](API-Error-codes). Zależności między obszarami przedstawiają [Moduły backendu](Backend-modules).

## Sposoby współpracy

| Mechanizm | Kiedy jest używany | Co wynika z wyboru |
| --- | --- | --- |
| Synchroniczne wywołanie kontraktu | Odczyt danych właściciela, walidacja lub zmiana potrzebna do zakończenia operacji. | Wyjątek może przerwać operację; kilka modułów może uczestniczyć w jednej transakcji PostgreSQL. |
| Synchroniczny `@EventListener` | Skutki zdarzenia, które muszą powstać razem ze zmianą biznesową. | Listener działa w wątku wydawcy i może uczestniczyć w jego transakcji, np. przy rozliczeniu rezerwacji po odwołaniu terminu przez studio. |
| `@TransactionalEventListener` | Czynność wykonywana po zatwierdzeniu źródłowej transakcji. | Wymaga rozróżnienia pracy w tym samym wątku i listenera oznaczonego dodatkowo `@Async`. |
| `@Async` + `@TransactionalEventListener` | Wysyłka powiadomień po zmianie biznesowej. | Nieudana próba push nie cofa zapisu zajęć. Modulith rejestruje publikację i umożliwia ponowne dostarczenie. |
| Port z implementacją w innym module | Użytkownik danych określa wymagany kontrakt, a dostawca go implementuje. | Kierunek importów pozostaje jednostronny; odpowiedzialność za dane pozostaje po stronie dostawcy. |

## Katalog najważniejszych operacji

Katalog grupuje porty według ich roli w procesach biznesowych. Podlinkowane pakiety zawierają sygnatury metod, typy wyników i Javadoc.

| Moduł / źródła | Kontrakty | Znaczenie dla innych obszarów |
| --- | --- | --- |
| [identity](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity) | `AccountLookup`, `AccountRoles`, `CurrentAccount`, `AccountStatistics` | Mapowanie tożsamości, aktywność i role konta, kontekst wywołującego oraz odczyty do raportów. `AuthenticatedAccount` przenosi dane uwierzytelnionego konta. |
| [customer](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/customer) | `CustomerProfiles`, `StaffAssignments`, `OwnTrainees`, `TraineeAssignments`, `CustomerInterests` | Uprawnienie działania za uczestnika, profil własny/dziecka, relacje z trenerem, przypisania i zainteresowania usługami. `ProfileChangeLog` zapisuje wybrane zmiany danych w audycie. |
| [staff](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/staff) | `StaffProfiles`, `StaffAvailability`, `TimeOffSubstitutions` | Profile kadry i kwalifikacje, dostępność oraz uzgadnianie skutków nieobecności w grafiku. |
| [offering](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/offering) | `ServiceTypes`, `PassVariantLookup`, `PassServiceCoverage`, `PassMakeupCoverage` | Rodzaj usługi, dostępne warianty i warunki zakupu oraz zakres usług i polityka odrabiania produktu. |
| [configuration](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/configuration) | `StudioSettings`, `BookingPolicies` | Strefa/waluta i parametry studia; rozwiązanie warstw polityki oraz wersjonowana zmiana nadpisań. Kontrakt polityki sam nie przepisuje rezerwacji. |
| [trainings](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/trainings) | `TrainingGroups` | Bieżące grupy i członkostwa wraz z datami i horyzontem automatycznego zapisu. Zmiany publikują `GroupMembershipChanged` i `TrainingGroupChanged`. |
| [scheduling](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling) | `GroupClassSchedule`, `GroupClassSeries`, `PersonalTrainingSchedule`, `PersonalTrainingPlanning` | Terminy dla rezerwacji, serie i wystąpienia, prywatne treningi personalne oraz kontrolowane utworzenie terminu. |
| [scheduling](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling) | `ScheduledEvents`, `EventParticipantCounts`, `SubstitutionOffers` | Odczyty raportowe z przydziałów, sprawdzenie uprawnienia trenera do terminu, ukończenie/odwołanie; liczba zajętych miejsc; kontekst aktywnego zastępstwa do powiadomień. |
| [booking](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking) | `Participations`, `ClassAutoCancellation`, `BookingOpenings`, `GroupAutoBooking` | Uczestnictwo i wyniki rezerwacji dla odczytów, okresowe sprawdzenie minimum uczestników, rozpoczęcie zapisów i automatyczny zapis członków stałych grup. |
| [membership](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership) | `BookingEntitlements`, `MakeupEntitlements` | Sprawdzenie i zarezerwowanie finansowania, jednorazowe wykorzystanie/zwrot wejścia albo odróbki. Operacje odbywają się w transakcji koordynatora rezerwacji. |
| [membership](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership) | `PersonalTrainingAccounting`, `PassPurchases` | Podgląd i wykonanie skutku odwołania/sporu oraz utworzenie i aktywacja karnetu po zakupie. |
| [membership](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership) | `TraineePasses`, `TraineeMakeupCredits`, `PassUsageHistory`, `PassChangeHistory`, `PassHolders`, `PassSales`, `ExpiringPasses` | Projekcje karnetów i odróbek, historii, aktywności, sprzedaży i zbliżających się wygaśnięć. Dane są udostępniane jako wyniki odczytu, bez eksportowania repozytorium JPA. |
| [documents](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/documents) | `DocumentRequirements`, `DocumentAcceptanceStatus`, `MarketingConsents` | Brakujące wymagane zgody przy rezerwacji, stan akceptacji i odbiorcy dopuszczający komunikaty marketingowe. |
| [communication](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication) | `PersonalAnnouncements` | Termin ostatniego ogłoszenia skierowanego indywidualnie do konta, wykorzystywany w raportowaniu klientów. |
| [files](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/files) | `StoredFiles` | Walidacja, przechowanie, pobranie i usunięcie treści wraz z metadanymi. Uprawnienie do wiadomości ustala wywołujący obszar komunikacji. |
| [audit](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/audit) | `AuditLog` | Dopisanie działania/różnic i odczyt historii wskazanego obiektu. Zapis audytu jest jawnie wywoływany przez obsługę danej operacji. |
| [shared.api](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/shared/api) | `ApiException`, `ApiProblem`, `Money`, odpowiedzi list/stron i pomocnicze typy autoryzacji | Wspólne formaty i pomocnicze typy techniczne. Modele biznesowe pozostają w poszczególnych modułach. |

`payments` i `reporting` realizują własne przypadki HTTP, korzystając z tych kontraktów. `integrations` zawiera deklarację granicy modułu; porty i synchronizacja kalendarza pozostają do zaimplementowania.

## Porty odwracające zależność

Port jest umieszczany po stronie modułu zgłaszającego potrzebę. Implementacja pozostaje przy danych, co pozwala uniknąć cyklu zależności:

| Kontrakt | Zgłasza potrzebę | Implementuje / dostarcza dane |
| --- | --- | --- |
| `customer.AccountEmails` | `customer` potrzebuje kontaktu kont bez zależności zwrotnej od `identity`. | `identity`, który już zależy od `customer`. |
| `scheduling.EventParticipantCounts` | `scheduling` musi chronić limit miejsc i powiadomić uczestników zmiany terminu. | `booking.internal.ScheduleChangesForBooking`, właściciel rezerwacji i kolejki. |
| `staff.TimeOffSubstitutions` | `staff` prowadzi decyzję o nieobecności, potrzebując planu zajęć i zastępstw. | `scheduling.internal.TimeOffSubstitutionPlanning`, właściciel terminów i operacji zastępstw. |

```mermaid
flowchart LR
    A[Zmiana grafiku w scheduling] --> P[Port EventParticipantCounts]
    B[ScheduleChangesForBooking w booking] -. implementuje .-> P
    B --> R[Rezerwacje i kolejka]
```

Strzałka implementacji pokazuje zależność kodu od interfejsu. W czasie wykonania Spring wstrzykuje implementację z `booking`, a grafik wywołuje ją w tym samym procesie.

## Wymagania transakcyjne kontraktów finansowania

Przy wywołaniu `BookingEntitlements.reserve` koordynator ma już blokadę terminu i odpowiedniej rezerwacji oraz utworzoną rezerwację w bazie. `membership` blokuje konkretny karnet, odświeża encję i dopisuje `ENTRY_RESERVED`; przypięcie karnetu do rezerwacji następuje po walidacji finansowania. Błąd na którymkolwiek kroku powoduje wycofanie całej operacji.

| Operacja | Efekt |
| --- | --- |
| `reserve` | Odejmuje jedno dostępne wejście albo zapisuje użycie karnetu bez limitu; powtórzenie przydziału nie zabiera drugiego wejścia. |
| `consume` | Rozlicza istniejący przydział jako wykorzystany, bez drugiego zmniejszenia salda. |
| `release(..., returnEntry)` | Zwraca przydzielone wejście albo rozlicza je jako wykorzystane; konsekwencję odwołania ustala koordynator. |
| `returnForCancelledEvent` | Zwraca przydział po odwołaniu przez studio; dla danych historycznych bez przydziału może zwrócić `null`. |
| `MakeupEntitlements.reserve/release` | Zużywa/oddaje konkretną odróbkę z kontrolą jej źródła, stanu, zakresu usług i ważności. |
| `PersonalTrainingAccounting.preview/cancel` | Wylicza i wykonuje dokładnie zaakceptowany skutek personalnego odwołania. Zmiana skutku wymaga ponownego potwierdzenia. |
| `PersonalTrainingAccounting.settleDispute` | Rozlicza wejście jako wykorzystane, a następnie wykonuje wybraną korektę lub przyznaje odróbkę; wynik jest odrębnym faktem decyzji. |
| `PassPurchases.createPending/activate` | Tworzy oczekujący karnet przy zamówieniu i aktywuje go wraz z potwierdzeniem obsługiwanej płatności. |

Ochrona przed ponownym wykonaniem zależy od operacji i jej klucza. Operacje wejść sprawdzają istniejący przydział i dziennik. Ponowna zapłata już opłaconego zamówienia `MOCK` kończy się `ORDER_NOT_PAYABLE`. Rozliczenia pracowników mają osobny UUID operacji; ponowienie wymaga zgodności autora i parametrów z pierwszym wywołaniem.

## Zdarzenia domenowe i ich odbiorcy

| Zdarzenie | Wydawca | Odbiorcy i moment |
| --- | --- | --- |
| `AccountInvited` | `identity` | `InvitationMailer`: synchronicznie w transakcji zaproszenia. Błąd e-maila zwraca `EMAIL_NOT_SENT` i wycofuje zapis zaproszenia. |
| `ScheduleEventChanged` | `scheduling` | `booking` aktualizuje granice bezpłatnego odwołania po przesunięciu i uruchamia kolejkę po zwiększeniu limitu; synchronicznie w transakcji zmiany. |
| `ScheduleChangesRecorded` | `scheduling` | `communication` wysyła powiadomienia na podstawie zapisanych komunikatów zmiany; po commicie. |
| `ScheduleEventCancelled` | `scheduling` | `booking` rozlicza odwołanie przez studio w tej samej transakcji; `communication` informuje odbiorców po zatwierdzeniu. Powód odwołania rozróżnia studio, klienta i zbyt małą liczbę osób. |
| `WaitlistPlaceAllocated` | `booking` | `communication` informuje o ofercie lub automatycznie przyznanym miejscu po commicie; przed opóźnioną wysyłką ponownie sprawdza aktualność przydziału. |
| `GroupMembershipChanged` | `trainings` | Opuszczenie grupy usuwa jej przyszłe automatyczne miejsca w tej samej transakcji; dołączenie/włączenie zapisu uruchamia uzupełnianie po commicie. |
| `TrainingGroupChanged` | `trainings` | `booking` uzupełnia automatyczne rezerwacje po zmianie grupy lub globalnego horyzontu. |
| `TimeOffChanged` | `staff` | `communication` informuje trenera o decyzji po commicie. Zmiany planu zastępstw są zlecane synchronicznie przez port `TimeOffSubstitutions`, a nie przez listener tego zdarzenia. |
| `SubstitutionOpened` | `scheduling` | `communication` ustala nadal uprawnionych i dostępnych kandydatów na podstawie bieżącego zgłoszenia, po commicie. |
| `SubstitutionDecided` | `scheduling` | `communication` informuje zainteresowanych prowadzących o rozstrzygnięciu; po commicie. |
| `PassLastEntryUsed` | `membership` | `communication` informuje o wykorzystaniu ostatniego dostępnego wejścia; po commicie. |

`MessageSent` i `AnnouncementSent` obsługują wewnętrzne procesy `communication`. `SeriesChange` jest rekordem danych opisującym zmianę serii. Współpraca modułów korzysta z mechanizmów Springa w jednym procesie, bez zewnętrznego brokera zdarzeń.

Modulith zapisuje publikacje dla listenerów transakcyjnych w `event_publication` i umożliwia ponowienie nieukończonej obsługi. Powiadomienia korzystają również z własnych kluczy deduplikacji. Wysyłka do FCM odbywa się poza transakcją PostgreSQL, więc ponowienie po przerwaniu komunikacji może doprowadzić do powtórnego fizycznego dostarczenia push. Sposób retry i preferencje: [Powiadomienia](Notifications).

## Jak zmieniać kontrakt

1. Określić właściciela reguły i koordynatora całego przypadku użycia.
2. Zdefiniować potrzebne dane wejścia/wyjścia, semantykę `null`, autoryzację, wersję, klucz ponowienia i wymagane blokady.
3. Wybrać moment współpracy zgodnie z wymaganą spójnością. Skutki warunkujące powodzenie rezerwacji wykonać w jej transakcji; niezależną wysyłkę powiadomień uruchomić po zatwierdzeniu.
4. Zmienić implementację i testy konsumentów, sprawdzić `ModuleArchitectureTest` i przypadki równoległych operacji.
5. Uaktualnić opis procesów i kontraktu razem z implementacją, rozróżniając działającą funkcję od struktury przygotowanej pod dalszy rozwój.

## Źródła szczegółowych reguł

- [Kontrakt karnetu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/BookingEntitlements.java), [kontrakt odróbki](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/MakeupEntitlements.java), [rozliczenie personalnego udziału](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/PersonalTrainingAccounting.java).
- [Sposób liczenia zajętych miejsc i skutki przesunięcia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/ScheduleChangesForBooking.java).
- [Synchroniczne rozliczenie odwołania przez studio](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/StudioCancellationSettlement.java), [reakcje na zmianę członkostwa](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/GroupAutoBookingTriggers.java).
- [Wysyłka zaproszenia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/invitation/InvitationMailer.java), [konfiguracja asynchronicznych powiadomień](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/notification/NotificationEventsConfiguration.java).
- [Przykłady odwróconych zależności: e-maile kont](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/customer/AccountEmails.java), [uczestnicy terminu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/EventParticipantCounts.java), [zastępstwa urlopowe](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/staff/TimeOffSubstitutions.java).
