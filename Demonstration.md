# Demonstracja produktu i scenariusze odbioru

## Jak przygotować pokaz

Pokaz powinien odpowiadać na pytanie, czy klient, trener i administrator mogą przeprowadzić spójny proces studia. Nie trzeba otwierać każdego ekranu. Najlepiej pokazać jedną historię od uprawnienia klienta przez zapis do obsługi trenera i administratora.

**Wersja scenariuszy:** `main 22b98bc`. Poniższe wyniki są **oczekiwaniami do sprawdzenia**, a nie deklaracją wykonania wszystkich scenariuszy podczas pisania Wiki. Faktycznie wykonane kontrole są osobno na stronie [Testing-and-quality](Testing-and-quality).

1. Uruchom nazwaną wersję zgodnie z [Local-development](Local-development).
2. Użyj środowiska dev/stage z fikcyjnymi danymi. Zanotuj datę pierwszego seedowania; część terminów pochodzi z tamtego tygodnia.
3. Przygotuj osobne sesje: administrator w przeglądarce oraz klient i trener w aplikacji mobilnej.
4. Sprawdź konto Firebase i jego powiązanie UID z seedem. Hasła i klucze dostarcza osoba uprawniona; nie są publikowane w Wiki.
5. Ustal, czy pokaz dotyczy LOG czy prawdziwego FCM. Dla LOG nie pokazuj braku systemowego push jako awarii rezerwacji.
6. Zapisuj utworzone na potrzeby pokazu zmiany, aby kolejny przebieg miał znany stan wyjściowy.

Nie odświeżaj dat demonstracji przez przypadkowe usuwanie historii Flyway lub edycję dawnych migracji. Użyj osobnej bazy z fresh seedem albo istniejących uprawnionych operacji aplikacji.

## Konta demonstracyjne

| Konto z seeda | Rola w pokazie | Przykład |
| --- | --- | --- |
| `beata.lis@seed.studioforyou.pl` | Administrator | Grafik, decyzje, raporty i rozliczenia. |
| `marek.nowak@seed.studioforyou.pl` | Trener | Podopieczny Tomasz, personalne terminy i zastępstwa. |
| `monika.dabrowska@seed.studioforyou.pl` | Klient/opiekun | Własny profil i dziecko Zosia. |
| `tomasz.lewandowski@seed.studioforyou.pl` | Klient | Pakiet personalny, historia i niezgodność. |
| `karolina.szymanska@seed.studioforyou.pl` | Trener i klient | Rozdzielenie kontekstu ról i rodziny. |

To przykładowe fikcyjne adresy z danych projektu. Istnienie w seedzie nie jest dowodem utworzenia użytkownika Firebase w dowolnym środowisku. Dokładne przypadki opisują [seed README](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/seed/README.md) i [instrukcja bazy](Database-instructions).

## Scenariusz 1 - klient i dziecko zapisują się na zajęcia

**Cel:** pokazać rozdzielenie konta, osoby i uprawnienia.

- Zaloguj Monikę. W aktualnej aplikacji klienta otwórz **Zajęcia**, wybierz profil dziecka i odpowiedni termin oferty.
- Sprawdź warunki, dokumenty i dostępne finansowanie. Zapisz Zosię, o ile spełnia warunki tego terminu.
- Przejdź do **Moje**, a następnie do karnetów właściwej osoby.
- Zalogowany trener/administrator otwiera ten sam termin i listę uczestników.

**Sprawdź:** zapis, saldo i dokumenty dotyczą Zosi, a nie Moniki; zdarzenie pojawia się w jej grafiku. Zmiana profilu nie może przenieść gotowego formularza na innego uczestnika. Backend ponownie kontroluje warunki, więc równoległa utrata miejsca może skończyć się czytelnym konfliktem.

Jeżeli seed nie daje dziecku uprawnienia do wybranego terminu, pokaż powód odmowy albo administrator przypisuje właściwy produkt zgodną operacją. Nie obchodź reguły zmianą ID w bazie.

## Scenariusz 2 - odwołanie i lista rezerwowa

**Cel:** pokazać, że stan udziału i konsekwencja dla wejścia są powiązane.

- Wybierz przyszłą aktywną rezerwację z zapisanymi warunkami anulowania.
- Otwórz odwołanie i przeczytaj skutek przed zatwierdzeniem.
- Sprawdź anulowanie w terminie i osobny przypadek po terminie.
- Na pełnych zajęciach objętych kolejką przygotuj oczekującą uprawnioną osobę. Zwolnij miejsce, a potem sprawdź automatyczny zapis albo ofertę z terminem potwierdzenia.

**Sprawdź:** rezerwacja, saldo/odróbka i historia są zgodne; przyznanie z kolejki respektuje bieżący karnet i dokumenty. Osoba nieuprawniona nie otrzymuje miejsca tylko dlatego, że czekała pierwsza. Warianty oferty i automatycznego zapisu zależą od polityki danych zajęć.

Odróbka nie musi powstać dla każdego karnetu lub każdego odwołania. Weryfikuj konkretną politykę, a nie pierwotny pomysł biznesowy.

## Scenariusz 3 - trening personalny i niezgodność

**Cel:** przejść od pracy trenera do decyzji administratora.

- Marek otwiera podopiecznego i jego pakiet oraz konkretny zakończony trening.
- Trener potwierdza odbycie zajęć.
- Tomasz otwiera termin i zgłasza niezgodność w dozwolonym oknie.
- Administrator przechodzi do **Niezgodności**, sprawdza podstawę i zapisuje dozwoloną decyzję.

**Sprawdź:** widoczne stany nie mylą potwierdzenia trenera ze zgodą klienta; zmiana rozliczenia wynika z decyzji i rodzaju finansowania. Po przekroczeniu okna nowy spór powinien być odrzucony. Domyślne okno wynosi 24 godziny od potwierdzenia trenera, lecz należy sprawdzić konfigurację studia i warunki terminu.

Nie oczekuj osobnego wymaganego przycisku „potwierdź obecność” klienta ani odliczania pierwotnie proponowanych sześciu godzin. [Dokładny proces](Module-workflows).

## Scenariusz 4 - urlop i zastępstwa

**Cel:** pokazać obsługę wielu terminów bez otwierania każdego osobno.

- Trener zgłasza nieobecność obejmującą kilka zajęć i wybiera terminy do szukania zastępstwa.
- Zostaw jeden właściwy termin odznaczony, aby pokazać rozróżnienie.
- Administrator przegląda wniosek i jego wpływ na grafik; inny uprawniony trener zgłasza kandydaturę do dostępnego zastępstwa.
- Administrator podejmuje decyzję zgodnie z trybem studia.

**Sprawdź:** zgłaszający nie widzi własnej oferty jako możliwości przejęcia; aktualne kwalifikacje, czas i sala są weryfikowane. Po przypisaniu zmienia się faktyczna kadra wydarzenia. Odznaczone terminy oraz konsultacje i warsztaty pozostają do ręcznej decyzji; nie są automatycznie odwołane.

## Scenariusz 5 - komunikacja, plik i preferencje

**Cel:** połączyć rozmowę, dostęp do danych i kanały powiadomień.

- Klient i przypisany trener otwierają rozmowę. Wyślij tekst oraz fikcyjny plik lub zdjęcie.
- Sprawdź pobranie załącznika z drugiego uprawnionego konta.
- W profilu klienta wyłącz tylko push jednego typu, pozostawiając skrzynkę. Wywołaj nowe zdarzenie tego typu.
- Zmień rolę konta dwurołowego i sprawdź odrębne preferencje.

**Sprawdź:** widoczność wiadomości i pliku jest zgodna z uczestnictwem w rozmowie. Nowe powiadomienie trafia wybranymi kanałami. Dla LOG potwierdzaj rekord/log, nie dostawę systemową. Stara historia nie znika po zmianie preferencji.

## Scenariusz 6 - historia instancji wydarzenia

**Cel:** pokazać ślad rzeczywistej zmiany organizacyjnej.

Administrator otwiera **Grafik → termin**, zmienia dozwolone parametry, np. godzinę, salę lub prowadzącego, i rozwija **Historię zmian** tej instancji. Sprawdza czas, autora i wartości przed/po. Osobno sprawdza, czy uczestnicy i trener mają aktualny termin i właściwe powiadomienie zgodne z preferencjami.

Historia konkretnego terminu nie jest historią wejść użytkownika ani logiem uprawnień konta.

## Scenariusz 7 - raport godzin i zapisane rozliczenie

**Cel:** rozróżnić bieżący grafik od uzgodnionego dokumentu rozliczeniowego.

- W panelu **Statystyki → Godziny instruktorów** wybierz miesiąc i pracownika; obejrzyj terminy bez potwierdzenia.
- Pokaż przeskok miesiąca i własny okres. Następnie otwórz eksport i świadomie wybierz jego osobny pełny miesiąc.
- W **Rozliczeniach** utwórz zapis na podstawie podglądu z uzgodnioną kwotą.
- Do porównania podstawy przygotuj zakończony, niepotwierdzony termin, który mieści się jeszcze w oknie trenera do 12 godzin po końcu - seed nie gwarantuje takiego terminu w dowolnej chwili. Zapisz rozliczenie, potem trener oznacza termin jako odbyty. Odśwież raport: status potwierdzenia się zmienia, a zapisana podstawa pozostaje taka jak przy zatwierdzeniu.
- W korekcie rozliczenia zaznacz pobranie godzin z aktualnego grafiku i porównaj nową podstawę z poprzednią. Historycznych godzin, sal ani prowadzących nie zmienia się w tym scenariuszu - edycja tych parametrów wymaga przyszłego, zaplanowanego terminu.
- Dodaj częściową wypłatę, sprawdź pozostałą kwotę, a błędny wpis wycofaj z powodem.
- Otwórz PDF i CSV zapisanych rozliczeń; sprawdź sumy oraz oszczędny czarno-biały wydruk.

**Sprawdź:** zatwierdzona podstawa nie zmienia się sama; korekta zachowuje poprzednią rewizję. Ponowienie tej samej operacji nie dubluje wypłaty, a nadpłata jest odrzucana. Zapis nie uruchamia bankowego przelewu.

Eksport PDF wymaga zainstalowanych zależności z lockfile, w tym `pdfmake`; po pobraniu zmian wykonaj `npm ci` i ponownie uruchom Vite. [Dokładny zakres](Reporting-and-settlements).

## Zapis wyniku odbioru

Dla każdego scenariusza wystarczy krótki zapis: **commit, środowisko, data, konto/rola, warunek początkowy, wykonane działanie, wynik oczekiwany, wynik rzeczywisty i odnośnik do błędu, jeżeli wystąpił**. Haseł i tokenów nie dołączaj.

Tak przygotowany zapis pozwala odróżnić pokaz użyteczności od pełnego testu wydajności, regresji lub audytu bezpieczeństwa. [Testy i jakość](Testing-and-quality) opisują pozostałe poziomy weryfikacji.
