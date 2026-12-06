# Przepływy biznesowe

Ta strona opisuje współpracę klienta, trenera i administratora w działającej aplikacji. Szczegóły granic modułów, transakcji i zdarzeń znajdują się w [przepływach technicznych](Module-workflows), a struktura danych w [modelu domeny](Domain-model-and-modules).

Stan opisu: `main` [`22b98bc`](https://github.com/studioforyou/zpi-studio/commit/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026 r. Nazwy funkcji odpowiadają [obecnej aplikacji mobilnej](Mobile-application) i [panelowi administratora](Admin-application).

## 1. Konto, uczestnik i rodzina

**Konto** jest tożsamością logowania. **Profil uczestnika** jest osobą zapisywaną na zajęcia i właścicielem karnetu. **Profil pracownika** opisuje prowadzącego. Jedno konto może mieć obie role oraz działać w imieniu dzieci. Dziecko może mieć profil bez własnego konta.

Zaproszenie wysłane przez uprawnionego pracownika/administratora prowadzi do publicznego ekranu przyjęcia zaproszenia. Token zaproszenia jest dowodem dostępu do tej operacji; zwykły login Firebase nie tworzy automatycznie aktywnego konta w studiu. Po zalogowaniu backend zwraca status, role i dopuszczalne profile.

Wybór dziecka zmienia uczestnika operacji, nie osobę uwierzytelnioną. Zapis, zakup, zgoda i odwołanie nadal są wykonywane przez konto rodzica, z serwerowym sprawdzeniem opieki. Wspólny widok rodziny nie pozwala zużywać karnetu jednej osoby na zapis drugiej.

## 2. Zakup i przedłużenie karnetu

Klient otwiera **Karnety → Kup karnet**, wybiera osobę, wariant oferty i początek ważności. Początek jest konkretną datą albo następuje po wskazanym karnecie tej osoby; obu wariantów nie podaje się jednocześnie. Wymagana jest akceptacja warunków sprzedaży.

1. Złożenie zamówienia zapisuje pozycję z ceną i tworzy oczekujący karnet.
2. Osobny krok płatności zmienia zamówienie na opłacone i aktywuje karnet w jednej transakcji.
3. Po odświeżeniu klient widzi stan i ważność karnetu dla wybranej osoby.

**Płatność jest obecnie symulowana (`MOCK`)**: klient potwierdza ją w aplikacji, a system od razu traktuje ją jako opłaconą. Nie jest to integracja z bankiem, BLIK, operatorem kart ani zweryfikowany webhook prawdziwej bramki. Rozliczenia pracowników to jeszcze inny proces, opisany [osobno](Reporting-and-settlements).

Przedłużenie może prowadzić do nowego zakupu. Odmowa przedłużenia jest zapisaną deklaracją, która wpływa na dalsze przypomnienia, a nie odwołaniem istniejących zapisów. Zmiany salda, zawieszenia i przedłużenia ważności mają własne zapisy historii.

## 3. Zapis na zajęcia grupowe

W **Zajęcia → Wszystkie** klient wybiera termin i otwiera jego szczegóły. Backend zwraca dostępność miejsca, ewentualny powód odmowy i karnety spełniające warunki na dzień zajęć. Klient wybiera dopuszczalne źródło wejścia i potwierdza zapis.

Warunki mogą obejmować: aktywnego uczestnika, czas otwarcia zapisów, status i pojemność zajęć, wiek, wymagane dokumenty, zgodność usługi i karnetu oraz niewykorzystane uprawnienie. Ostateczne sprawdzenie odbywa się w momencie zapisu; podgląd wolnego miejsca nie jest rezerwacją tego miejsca na czas czytania ekranu.

Skuteczny zapis łączy rezerwację z rozliczeniem wejścia i odświeża grafik oraz saldo. Uczestnik widzi wydarzenie w **Zajęcia → Moje**. Trener może zapisać osobę przez szczegóły swoich zajęć zgodnie z jej warunkami; administrator ma odrębne operacje studia. Miejsce dodane przez studio bez karnetu jest jawnie tak oznaczone i nie ma skutku w saldzie nieistniejącego karnetu.

## 4. Lista rezerwowa

Na pełnych zajęciach objętych kolejką klient zamiast zwykłego zapisu dostaje **Dołącz do listy rezerwowej**. Dołączenie samo nie obciąża wejścia. Widok pokazuje pozycję i, jeśli dotyczy, powód blokujący przydział - np. brak dokumentu.

Gdy zwalnia się miejsce, system bierze pod uwagę kolejność oraz aktualną zdolność uczestnika do zapisu. Nieuprawniona w tej chwili osoba może zostać pominięta; pozycja w kolejce nie gwarantuje bezwarunkowej promocji.

| Polityka terminu | Zachowanie |
| --- | --- |
| Bez wymogu potwierdzenia | Pierwsza uprawniona osoba zostaje automatycznie zapisana. |
| Z czasem na potwierdzenie | Osoba otrzymuje ofertę miejsca z terminem ważności; musi ją potwierdzić. |
| Rezygnacja lub wygaśnięcie oferty | Miejsce może zostać przekazane dalej. |
| Warunki zmieniły się przed potwierdzeniem | Serwer odmawia zapisu i zwraca aktualny powód. |

**Miejsce do potwierdzenia** jest innym stanem niż aktywna rezerwacja. Reguła i czas ważności oferty wynikają z polityki zajęć, nie ze stałego założenia interfejsu.

## 5. Odwołanie i odróbka

Przed zatwierdzeniem odwołania klient otrzymuje skutek zwrócony przez serwer. Znaczenie ma termin, obowiązująca polityka, źródło wejścia i warunki zapisane przy rezerwacji. Nie należy z góry zakładać, że każde odwołanie odda zwykłe wejście albo zawsze utworzy odróbkę.

- **Zajęcia grupowe** mają własne reguły zwrotu przy odwołaniu w terminie i po terminie.
- **Trening personalny** może dać nową odróbkę, zwrócić istniejącą odróbkę, pozostawić wejście utracone albo nie zmienić salda, gdy udział nie był finansowany wejściem. Dostępny wynik zależy także od warunków karnetu.
- **Odwołanie przez studio** jest inną przyczyną niż odwołanie przez klienta i jest obsługiwane przez osobny przebieg.

W personalnym odwołaniu klient wysyła zapamiętaną wersję rezerwacji i oczekiwany skutek. Jeżeli serwer wyliczy inny skutek lub ważność odróbki, zwraca `CANCELLATION_CONSEQUENCE_CHANGED`. Ekran powinien pobrać i przedstawić nowe warunki; użytkownik potwierdza je ponownie.

Dostępna odróbka ma własny termin ważności i warunki wykorzystania. Nie jest dodatkowym saldem dowolnego karnetu. Rezerwacja z odróbki, jej zużycie oraz ewentualny zwrot są związane z konkretnym kredytem i nie mogą zostać wykonane dwa razy. Zakładka/sekcja odróbek pokazuje tylko dostępne uprawnienia; minione i wykorzystane przykłady należą do historii.

## 6. Trening personalny: planowanie, obecność i spór

Trener planuje termin z głównego **Grafiku**, wybierając uczestnika, usługę, czas, salę i dopuszczalny karnet. Podgląd sprawdza m.in. konflikty prowadzącego, sali i uczestnika, dokumenty i pokrycie karnetem. Zapis tworzy wydarzenie, rezerwację i powiązanie źródła wejścia w jednej transakcji; może także rozpocząć przypisanie uczestnika do trenera.

**Uprawnienie jest rezerwowane przy planowaniu.** Obecna implementacja nie ma osobnego przycisku klienta „potwierdź odbycie” ani mechanizmu, który dopiero po sześciu godzinach od takiego przycisku odejmuje wejście.

Trener oznacza obecność i odbycie treningu. Dla prowadzącego/asystenta okno oznaczania obecności obejmuje czas od rozpoczęcia do 12 godzin po zakończeniu terminu; później korekty obsługuje administrator. Oznaczenie zajęć jako odbytych uzupełnia nieoznaczone osoby jako obecne.

Po zakończeniu personalnego terminu i potwierdzeniu przez trenera klient może zgłosić niezgodność, podając powód. Okno jest liczone od `trainer_confirmed_at` według ustawienia studia `personalTrainingDisputeHours` (domyślnie 24 godziny). Sam upływ czasu nie tworzy nowego obciążenia: zamknięcie niezaskarżonego okna jest wyliczane w odczycie stanu.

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

Diagram przedstawia przebieg biznesowy; warunki serwera wymagają zarówno zakończenia terminu, jak i potwierdzenia przez trenera, niezależnie od kolejności ich odczytu w UI.

Administrator w **Niezgodnościach** widzi źródło finansowania i dozwolone opcje. Może uznać spór i oddać wejście/odróbkę, uznać go z przyznaniem nowej odróbki albo odrzucić. Rodzaj źródła, jego ważność i wcześniejsze rozliczenie mogą wykluczać niektóre opcje. Wymagane uzasadnienie, wynik i autor pozostają w historii; ponowne rozstrzygnięcie zamkniętego sporu jest odrzucane.

## 7. Podopieczny i dane treningowe

Trener otwiera **Treningi → Podopieczni**. Lista ma kompaktowy skrót pakietu i najbliższego terminu, a karta osoby rozdziela pakiet, historię, kartę treningową i profil. Grafik całego tygodnia pozostaje w głównym Grafiku trenera.

Cele i doświadczenie w karcie są współdzielone przez aktualnych trenerów uczestnika. Edycja ma wersję. Gdy inny trener zapisze zmianę wcześniej, aplikacja pokazuje nowszy zapis i umożliwia świadome ponowienie własnej edycji.

Dane zdrowotne mają dodatkową kontrolę: wymagane są uprawnienie i zgoda dotycząca relacji tego trenera z uczestnikiem. Ograniczenia zdrowotne są dodawane i archiwizowane; archiwizacja zachowuje autora oraz czas, zamiast usuwać ślad wcześniejszego ograniczenia. Brak danych, brak zgody i brak uprawnienia to różne stany.

## 8. Stałe grupy

Administrator tworzy grupę, dodaje członków i wiąże serie zajęć. Członkostwo opisuje przynależność do grupy, a rezerwacja dotyczy konkretnego terminu.

Automatyzacja próbuje zapisywać członków na terminy w horyzoncie ustawionym dla grupy albo studia (domyślnie cztery tygodnie). Weryfikuje uprawnienia uczestnika i warunki każdej rezerwacji. Brak odpowiedniego karnetu, dokumentu lub miejsca wymaga widocznego wyniku próby i reakcji studia; nie jest podstawą do cichego przyznania darmowego wejścia.

W aplikacji trenera zakładka **Grupy** nadal jest miejscem przyszłej funkcji. Działający panel administracyjny grup nie oznacza wdrożenia tego widoku mobilnego.

## 9. Urlop i zastępstwa

1. Trener podaje okres i powód nieobecności, ogląda pokrywające się zajęcia grupowe i personalne, wybiera terminy do szukania zastępstwa. Dostępne są zaznaczenie i odznaczenie wszystkich.
2. Wniosek czeka na decyzję studia. Wybrane oferty powstają po zatwierdzeniu nieobecności; wcześniej utworzone, niezależne zgłoszenia pozostają osobnymi zgłoszeniami.
3. Inny uprawniony trener widzi ofertę w **Treningi → Zastępstwa** i może się zgłosić. Własny wniosek nie powinien występować jako dostępne zadanie do przejęcia.
4. Zależnie od ustawienia studia zgłoszenie wymaga akceptacji. Administrator może zbiorczo zatwierdzić kandydatów albo przypisać jednego zastępcę do wybranych terminów; konflikt i dostępność są oceniane dla każdego terminu.
5. Dopiero rzeczywiste przypisanie zmienia kadrę wydarzenia. Rezerwacje uczestników i ich wejścia nie zmieniają się od samej zmiany prowadzącego.

**Odznaczone zajęcia i konsultacje są do ręcznej decyzji administratora.** Nieobecność nie odwołuje ich automatycznie. Wycofanie nieobecności zamyka powiązane otwarte oferty, ale nie odwraca już przyjętych zastępstw w grafiku.

## 10. Dokumenty i komunikacja

Dokument ma wersję obowiązującą, wymagania dla usług i stan akceptacji uczestnika. Publikacja nowszej wymaganej wersji może powodować konieczność ponownej akceptacji. Klient czyta ją w Profilu i akceptuje dla siebie albo dziecka, dla którego ma prawo działać. Brak wymaganej zgody może zablokować zapis. Opcjonalne zgody możliwe do cofnięcia mają osobny przebieg.

W aktualnym panelu nie ma interfejsu administracyjnego publikowania wersji dokumentów. Istnienie tabel, danych seed i operacji akceptacji po stronie klienta nie oznacza gotowej konsoli zarządzania dokumentami.

Rozmowy i pliki są dostępne wyłącznie ich uprawnionym uczestnikom. Powiadomienia korzystają z odrębnych kanałów push i skrzynki aplikacji, z preferencjami przypisanymi do konta oraz roli. Nie każde zdarzenie musi być widoczne w obu kanałach, jeśli użytkownik wyłączył jeden z nich. Szczegóły dostarczania i załączników: [Powiadomienia i komunikacja](Notifications).

## 11. Którą historię otworzyć

| Pytanie | Właściwa historia |
| --- | --- |
| Kiedy uczestnik miał zajęcia i czy był obecny? | Historia treningów, zakładka Zajęcia; porządek według terminu zajęć. |
| Skąd zmieniło się saldo i jakie wejście zarezerwowano? | Historia wejść; porządek według operacji. Miesięczna historia pomija przyszłe rezerwacje; arkusz konkretnego karnetu obejmuje także zarezerwowane wejścia. Rezerwacja nie jest dowodem obecności. |
| Kto zmienił godzinę, salę, status lub prowadzącego konkretnego terminu? | Historia zmian w szczegółach wydarzenia panelu administratora. |
| Kto nadał rolę albo zawiesił konto? | Historia konta i globalna Historia kont. |
| Co próbowano wysłać i jaki był wynik dostarczenia? | Historia wysyłek w Komunikacji. |
| Na jakiej podstawie ustalono kwotę i jakie wypłaty zapisano? | Zapisane godziny, Historia zmian i Wypłaty konkretnego rozliczenia. |

## 12. Scenariusze do odbioru funkcjonalnego

Poniższa lista jest instrukcją odbioru, nie deklaracją wykonania tych testów w produkcji:

| Scenariusz | Oczekiwany wynik |
| --- | --- |
| Rodzic kupuje karnet i zapisuje dziecko | Karnet oraz rezerwacja należą do dziecka; konto rodzica jest wykonawcą operacji. |
| Dwie osoby próbują zająć ostatnie miejsce | Serwer dopuszcza najwyżej dozwoloną pojemność; druga osoba otrzymuje bieżący stan lub kolejkę. |
| Klient traci możliwość zapisu, czekając w kolejce | Widzi powód pominięcia; nie otrzymuje nieuprawnionej rezerwacji. |
| Warunki odwołania zmieniają się między podglądem i zatwierdzeniem | Operacja wymaga ponownego potwierdzenia aktualnej konsekwencji. |
| Klient zgłasza spór personalny po upływie okna | Backend odrzuca spór, niezależnie od pozostawionego otwartego ekranu. |
| Trener odznacza zajęcia przy urlopie | Studio widzi ręczną decyzję do wykonania; termin nie znika sam z grafiku. |
| Administrator zmienia grafik po zapisaniu rozliczenia | Raport bieżący może się zmienić, ale zapisane rozliczenie dopiero po jawnej korekcie i odświeżeniu godzin. |

## Źródła reguł

- [Zakup i płatność MOCK](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/payments/internal/PassOrderService.java).
- [Rezerwacje grupowe](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/GroupClassBookingService.java), [kolejka](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/GroupClassWaitlistService.java).
- [Planowanie personalne](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingPlanningService.java), [odwołanie i zgłoszenie sporu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingService.java), [decyzja administratora](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/booking/internal/PersonalTrainingDisputes.java).
- [Skutki rozliczenia wejścia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/PersonalTrainingAccounting.java), [ustawienia studia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/configuration/StudioSettings.java).
- [Widok urlopów i wyboru zastępstw w aplikacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/schedule/presentation/time_off_list_screen.dart), [plan pokrycia nieobecności w panelu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/staff/TimeOffCoverage.tsx).
- [Dokumenty klienta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/documents/internal/OwnDocumentController.java), [historia i rozdzielenie zajęć od wejść](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/trainings/presentation/training_history_screen.dart).
