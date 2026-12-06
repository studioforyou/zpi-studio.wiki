# Przepływy biznesowe

Klient, trener i administrator pracują na wspólnych danych studia. Rezerwacja łączy uczestnika, termin i źródło wejścia; zmiany są widoczne w grafiku, karnetach i odpowiednich historiach. Ta strona opisuje przebieg codziennych zadań. Kontrakty, transakcje i zdarzenia opisują [przepływy modułów](Module-workflows).

## Konto, uczestnik i rodzina

**Konto** identyfikuje osobę logującą się. **Profil uczestnika** jest właścicielem karnetu i osobą zapisywaną na zajęcia. **Profil pracownika** opisuje prowadzącego. Jedno konto może obsługiwać obie role oraz profile dzieci.

Uprawniony pracownik lub administrator wysyła zaproszenie. Odbiorca otwiera link z tokenem i przyjmuje zaproszenie. Po logowaniu Firebase aplikacja pobiera z backendu status konta, role i dostępne profile.

Rodzic wybiera dziecko jako uczestnika zakupu, zapisu, akceptacji dokumentu lub odwołania. Backend sprawdza jego relację opieki. W historii wykonawcą pozostaje konto rodzica, a właścicielem karnetu lub rezerwacji dziecko. Każda osoba korzysta z własnych uprawnień, również przy wspólnym widoku rodziny.

## Zakup i przedłużenie karnetu

Klient otwiera **Karnety → Kup karnet**, wybiera osobę, wariant oferty i początek ważności. Może wskazać datę albo rozpoczęcie po innym karnecie tej osoby. Akceptuje warunki sprzedaży i składa zamówienie.

1. System zapisuje cenę zamówienia i tworzy oczekujący karnet.
2. Potwierdzenie płatności zmienia zamówienie na opłacone i aktywuje karnet w jednej transakcji.
3. Klient widzi ważność i dostępne wejścia dla wybranej osoby.

Płatność działa w trybie **MOCK**: potwierdzenie w aplikacji symuluje opłacenie zamówienia. Integracja z operatorem płatności pozostaje do wdrożenia.

Przedłużenie może prowadzić do zakupu kolejnego karnetu. Deklaracja rezygnacji z przedłużenia wyłącza odpowiednie przypomnienia. Dotychczasowe rezerwacje zachowują swój stan. Korekty salda, zawieszenia i zmiany ważności trafiają do historii karnetu.

## Zapis na zajęcia grupowe

W **Zajęcia → Wszystkie** klient wybiera termin. Szczegóły pokazują dostępność miejsca, warunki udziału i dopuszczalne źródła wejścia. Po wyborze karnetu lub odróbki klient potwierdza zapis.

Backend sprawdza aktywność uczestnika, okno zapisów, status i pojemność zajęć, wiek, dokumenty, zgodność usługi oraz dostępne uprawnienie. Sprawdzenie następuje ponownie przy zapisie, dzięki czemu równoległe próby zajęcia ostatniego miejsca uwzględniają bieżący stan.

Skuteczny zapis łączy rezerwację z rozliczeniem wejścia i odświeża saldo. Termin pojawia się w **Zajęcia → Moje**. Trener może zapisać osobę przez szczegóły prowadzonych zajęć zgodnie z jej warunkami. Administrator korzysta z operacji studia, w tym jawnie oznaczonego zapisu bez karnetu.

## Lista rezerwowa

Na pełnych zajęciach objętych kolejką klient wybiera **Dołącz do listy rezerwowej**. Dołączenie pozostawia saldo bez zmian. Ekran pokazuje pozycję i ewentualną przeszkodę w przydziale, np. brak dokumentu.

Po zwolnieniu miejsca system sprawdza kolejno oczekujących i ich aktualną możliwość zapisu. Osoba z niespełnionym warunkiem może zostać pominięta na rzecz kolejnej uprawnionej osoby.

| Polityka lub sytuacja | Wynik |
| --- | --- |
| Zapis bez potwierdzenia | Pierwsza uprawniona osoba zostaje automatycznie zapisana. |
| Oferta z czasem na potwierdzenie | Osoba otrzymuje czasowo utrzymywane miejsce, które musi zaakceptować. |
| Rezygnacja lub wygaśnięcie oferty | Miejsce może przejść do następnej osoby. |
| Zmiana warunków przed potwierdzeniem | Serwer odmawia zapisu i podaje aktualną przyczynę. |

Oferta miejsca staje się rezerwacją po skutecznym potwierdzeniu. Czas na decyzję wynika z polityki terminu.

## Odwołanie i odróbka

Przed zatwierdzeniem odwołania aplikacja pokazuje konsekwencję wyliczoną przez serwer. Wynik zależy od czasu odwołania, polityki, źródła wejścia oraz warunków zapisanych przy rezerwacji.

| Przypadek | Zasada |
| --- | --- |
| Zajęcia grupowe | Zwrot lub utrata wejścia wynikają z reguł odwołania w terminie i po terminie. |
| Trening personalny | Możliwe są nowa odróbka, zwrot użytej odróbki, utrata wejścia lub brak zmiany salda, zależnie od finansowania i warunków. |
| Odwołanie przez studio | Obowiązuje osobna przyczyna i przebieg rozliczenia. |

Przy odwołaniu personalnym klient wysyła wersję rezerwacji i oczekiwany skutek. Jeżeli konsekwencja lub ważność odróbki uległa zmianie, `CANCELLATION_CONSEQUENCE_CHANGED` wymaga pobrania nowych warunków i ponownego potwierdzenia.

Odróbka ma własną ważność i warunki wykorzystania. Rezerwacja, zużycie oraz zwrot są związane z konkretnym kredytem, co chroni przed podwójnym wykorzystaniem. Sekcja dostępnych odróbek służy do ponownego zapisu; wcześniejsze operacje są w historii.

## Trening personalny: planowanie i odbycie

Trener w **Grafiku** wybiera uczestnika, usługę, czas, salę i dopuszczalny karnet. Podgląd sprawdza konflikty trenera, sali i uczestnika, dokumenty oraz pokrycie karnetem. Zapis tworzy wydarzenie, rezerwację i powiązanie wejścia w jednej transakcji; może także rozpocząć przypisanie uczestnika do trenera.

Wejście jest rezerwowane przy planowaniu. Trener oznacza obecność oraz odbycie treningu od rozpoczęcia do 12 godzin po zakończeniu terminu. Oznaczenie zajęć jako odbytych uzupełnia nieoznaczonych uczestników jako obecnych. Po zamknięciu okna administrator może korygować obecność.

### Niezgodność i decyzja administratora

Po zakończeniu treningu i potwierdzeniu go przez trenera klient może zgłosić niezgodność z uzasadnieniem. Okno jest liczone od `trainer_confirmed_at` według ustawienia `personalTrainingDisputeHours`, domyślnie 24 godziny. Po jego zamknięciu rozliczenie bez sporu jest prezentowane jako końcowe. Upływ tego czasu pozostawia wcześniej zarezerwowane wejście bez dodatkowego obciążenia.

```mermaid
flowchart LR
    A[Zaplanowany termin i wejście] --> B[Potwierdzenie przez trenera]
    B --> C[Zakończony trening]
    C --> D{Zgłoszenie w oknie czasu}
    D -->|Nie| E[Rozliczenie końcowe]
    D -->|Tak| F[Spór otwarty]
    F --> G[Decyzja administratora]
    G --> E
```

Zgłoszenie wymaga obu warunków: zakończenia terminu i potwierdzenia przez trenera. Klient korzysta z możliwości zgłoszenia niezgodności; osobne potwierdzenie obecności przez klienta nie jest wymaganym etapem.

W **Niezgodnościach** administrator widzi źródło finansowania i dozwolone skutki. Może uznać spór ze zwrotem wejścia lub odróbki, przyznać nową odróbkę albo odrzucić zgłoszenie. Rodzaj źródła, ważność i wcześniejsze rozliczenie określają dostępność opcji. Uzasadnienie, autor i wynik pozostają w historii. Zamknięty spór jest rozstrzygany jeden raz.

## Praca z podopiecznym

**Treningi → Podopieczni** pokazują kompaktowy skrót pakietu i najbliższy termin. Karta osoby rozdziela **Pakiet, Historię, Kartę i Profil**. Grafik całego tygodnia, obejmujący wszystkich podopiecznych, pozostaje w głównym Grafiku.

Cele i doświadczenie w karcie są współdzielone przez aktualnych trenerów uczestnika. Wersja zapisu chroni równoległą edycję: po konflikcie aplikacja pokazuje nowsze dane i pozwala ponowić własne zmiany.

Sekcja zdrowotna wymaga dodatkowego uprawnienia oraz zgody zapisanej na relacji konkretnego trenera z uczestnikiem. Ograniczenia zdrowotne można dodawać i archiwizować. Archiwizacja zachowuje autora oraz czas, dzięki czemu wcześniejsze informacje pozostają w historii.

## Stałe grupy

Administrator tworzy grupę, dodaje członków i wiąże serie zajęć. Członkostwo określa skład, a rezerwacje zapisują udział w poszczególnych terminach.

Automatyzacja próbuje zapisywać członków w horyzoncie grupy lub studia, domyślnie czterech tygodni. Sprawdza karnet, dokumenty, wiek oraz miejsce. Wyniki prób pozwalają administratorowi uzupełnić brakujące warunki i ponowić obsługę.

Grupami stałymi zarządza panel administracyjny. Mobilna zakładka Grupy trenera jest oznaczona „wkrótce”.

## Urlop i zbiorcze zastępstwa

1. Trener podaje okres i powód nieobecności oraz wybiera z listy zajęcia grupowe i personalne do szukania zastępstwa. Może zaznaczyć lub odznaczyć wszystkie.
2. Wniosek trafia do decyzji studia. Zatwierdzenie tworzy oferty dla wybranych terminów. Niezależne, wcześniejsze zgłoszenia pozostają osobnymi rekordami.
3. Inny uprawniony trener otwiera **Treningi → Zastępstwa** i zgłasza gotowość. Dostępne oferty pomijają własne zgłoszenia do zastąpienia.
4. Zgodnie z ustawieniem studia kandydatura jest przyjmowana bezpośrednio lub czeka na akceptację. Administrator może zbiorczo zatwierdzić kandydatów albo przypisać jednego zastępcę do wybranych terminów.
5. Każdy termin przechodzi własną kontrolę dostępności i konfliktów. Skuteczne przypisanie zmienia kadrę wydarzenia, zachowując rezerwacje i wejścia uczestników.

Odznaczone zajęcia, konsultacje i warsztaty pozostają do ręcznej decyzji administratora. Wycofanie nieobecności zamyka powiązane otwarte oferty, a przyjęte już zastępstwa pozostają w grafiku.

## Dokumenty i komunikacja

Dokument ma obowiązującą wersję i wymagania dla usług. Klient czyta go w **Profilu** oraz akceptuje dla siebie lub dziecka. Wymagana nowa wersja może wymagać ponownej akceptacji przed zapisem. Opcjonalne zgody możliwe do cofnięcia mają osobny przebieg. Publikowanie wersji z panelu administratora jest w zakresie rozwoju.

Rozmowy i pliki są dostępne ich uprawnionym uczestnikom. Powiadomienia używają kanałów push i skrzynki aplikacji, z preferencjami konta i roli. [Komunikacja](Notifications) opisuje dostarczanie, ustawienia kanałów i historię wysyłek.

## Właściwa historia do zadania

| Potrzebna informacja | Miejsce |
| --- | --- |
| Terminy i obecność uczestnika | Historia treningów, zakładka Zajęcia; kolejność według terminu. |
| Operacje na saldzie i rezerwacje wejść | Historia wejść; kolejność operacji. Widok miesięczny pomija przyszłe rezerwacje, a arkusz konkretnego karnetu obejmuje też przyszłe wykorzystanie. |
| Zmiana godziny, sali, statusu lub kadry terminu | Historia zmian w szczegółach wydarzenia panelu administratora. |
| Zmiana statusu konta, roli lub uprawnienia | Historia konta albo globalna Historia kont. |
| Próby dostawy komunikatów | Historia wysyłek w Komunikacji. |
| Podstawa uzgodnionej kwoty i wypłaty | Zapisane godziny, Historia zmian i Wypłaty konkretnego rozliczenia. |

## Sprawdzanie przepływów

| Zadanie | Oczekiwany rezultat |
| --- | --- |
| Rodzic kupuje karnet i zapisuje dziecko | Karnet i rezerwacja należą do dziecka; konto rodzica pozostaje wykonawcą. |
| Dwie osoby próbują zająć ostatnie miejsce | Zapis respektuje pojemność; druga osoba otrzymuje bieżący stan lub możliwość kolejki. |
| Oczekująca osoba traci możliwość zapisu | Przydział uwzględnia zmianę, a widok podaje przyczynę pominięcia. |
| Konsekwencja odwołania zmienia się po podglądzie | Ekran wymaga potwierdzenia nowych warunków. |
| Klient zgłasza spór po oknie czasu | Serwer odrzuca nowe zgłoszenie. |
| Trener odznacza zajęcia przy urlopie | Studio widzi termin do ręcznej decyzji. |
| Trener potwierdza zakończony termin po zapisaniu rozliczenia | Raport bieżący uwzględnia potwierdzenie, a zapisane rozliczenie zachowuje podstawę do jawnej korekty. |

Praktyczne kroki i dane: [Scenariusze demonstracyjne](Demonstration).

## Źródła reguł

- [Zakup i płatność MOCK](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/payments/internal/PassOrderService.java).
- [Rezerwacje grupowe](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/GroupClassBookingService.java), [kolejka](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/GroupClassWaitlistService.java).
- [Planowanie personalne](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingPlanningService.java), [odwołanie i zgłoszenie sporu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingService.java), [decyzja administratora](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingDisputes.java).
- [Skutki rozliczenia wejścia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/PersonalTrainingAccounting.java), [ustawienia studia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/configuration/StudioSettings.java).
- [Widok urlopów i wyboru zastępstw w aplikacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/schedule/presentation/time_off_list_screen.dart), [plan pokrycia nieobecności w panelu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/staff/TimeOffCoverage.tsx).
- [Dokumenty klienta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/documents/internal/OwnDocumentController.java), [historia i rozdzielenie zajęć od wejść](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/trainings/presentation/training_history_screen.dart).
