# Cel, zakres i wymagania

## Cel projektu

Studio treningowe musi koordynować ofertę, sale, prowadzących i uczestników. Zapis na zajęcia zależy od wolnego miejsca, uprawnień z karnetu, wieku uczestnika oraz zaakceptowanych dokumentów. Odwołanie terminu wpływa jednocześnie na grafik, saldo wejść i informację przekazywaną klientowi.

StudioForYou łączy te czynności w jednym systemie. Klienci otrzymują możliwość samodzielnej obsługi zapisów i karnetów, trenerzy dostęp do grafiku i danych podopiecznych, a administrator narzędzia do organizacji pracy studia i rozliczeń.

## Użytkownicy

| Użytkownik | Zadania |
| --- | --- |
| Klient | Przeglądanie oferty, zakup lub korzystanie z przydzielonego karnetu, rezerwacja i odwołanie zajęć, historia wejść, dokumenty i kontakt ze studiem. |
| Rodzic lub opiekun | Obsługa własnego profilu oraz profili dzieci z jednego konta, z osobnymi zapisami, karnetami i dokumentami każdej osoby. |
| Trener | Prowadzenie zajęć, przegląd grafiku, obsługa podopiecznych, oznaczanie obecności, dostępność, zgłaszanie nieobecności i organizacja zastępstw. |
| Administrator studia | Zarządzanie użytkownikami, ofertą, grupami, salami, grafikiem i karnetami; rozstrzyganie spraw oraz raporty i rozliczenia. |

Jedno konto może mieć kilka ról. Profil uczestnika określa osobę korzystającą z zajęć, a profil pracownika osobę prowadzącą. Dziecko może korzystać ze studia bez własnego loginu, przez konto opiekuna.

## Zakres rozwiązania

System obejmuje aplikację mobilną klienta i trenera, panel webowy administratora oraz wspólny backend z bazą danych. Jedno wdrożenie obsługuje jedno studio.

Zakup karnetu korzysta z płatności testowej `MOCK`. Miesięczne rozliczenia pracowników zapisują uzgodnione kwoty i historię wypłat wykonanych poza aplikacją. Integracje z operatorem płatności, bankiem i systemem księgowym są kierunkami dalszego rozwoju.

## Wymagania funkcjonalne

| Identyfikator | Wymaganie | Sposób realizacji |
| --- | --- | --- |
| F01 | Użytkownik uzyskuje dostęp do konta i funkcji swojej roli. | Zaproszenie, aktywacja i logowanie przez Firebase, role i uprawnienia nadawane przez studio. |
| F02 | Opiekun obsługuje siebie i dzieci z jednego konta. | Powiązane profile z oddzielnymi karnetami, rezerwacjami i dokumentami. |
| F03 | Studio definiuje ofertę usług i karnetów. | Rodzaje usług, warianty cenowe, liczba wejść, ważność i zakres usług produktu. |
| F04 | Administrator planuje zajęcia z uwzględnieniem prowadzących i sal. | Terminy pojedyncze i cykliczne, dostępność kadry, kontrola konfliktów, zmiany i historia terminu. |
| F05 | Klient zapisuje się na zajęcia spełniające warunki uczestnictwa. | Kontrola miejsca, wieku, dokumentów i finansowania. |
| F06 | Klient odwołuje rezerwację ze znanym skutkiem dla wejścia. | Podgląd konsekwencji, termin odwołania, aktualizacja karnetu lub odróbki. |
| F07 | Studio wykorzystuje zwolnione miejsca na pełnych zajęciach. | Lista rezerwowa z automatycznym zapisem lub czasową ofertą potwierdzenia miejsca. |
| F08 | Trener obsługuje współpracę personalną z podopiecznym. | Karta podopiecznego, pakiety, historia, planowanie treningów z kontrolą kolizji uczestnika i potwierdzanie odbycia. |
| F09 | Klient może zgłosić niezgodność rozliczenia treningu personalnego. | Okno zgłoszenia po potwierdzeniu trenera i decyzja administratora. |
| F10 | Studio prowadzi stałe grupy uczestników. | Członkostwo, serie zajęć oraz automatyczne rezerwacje zgodne z uprawnieniami. |
| F11 | Kadra zgłasza nieobecności i organizuje zastępstwa. | Wniosek, wybór zajęć do zastępstwa, kandydatury i decyzje studia. |
| F12 | Użytkownik komunikuje się ze studiem i otrzymuje informacje o zmianach. | Rozmowy, załączniki, ogłoszenia, skrzynka powiadomień i push z preferencjami kanałów. |
| F13 | Administrator analizuje działalność studia. | Raporty klientów, frekwencji, zapisów, sprzedaży i godzin kadry. |
| F14 | Administrator prowadzi miesięczne rozliczenia pracowników. | Zapis podstawy godzin, kwoty, korekt i wypłat oraz eksport zestawień. |

[Historyjki użytkowników](Requirements-traceability) wiążą wymagania z zadaniami zespołu. Szczegółowe reguły opisują [przebiegi zadań](Business-workflows), [aplikacja mobilna](Mobile-application) i [panel administratora](Admin-application).

## Wymagania jakościowe

| Identyfikator | Wymaganie | Rozwiązanie i weryfikacja |
| --- | --- | --- |
| N01 | Dostęp do danych odpowiada roli i relacji użytkownika z daną osobą lub zajęciami. | Weryfikacja tokenu, statusu konta, uprawnień i powiązań na backendzie; testy odmowy dostępu. |
| N02 | Równoległe operacje zachowują poprawne limity miejsc i salda wejść. | Transakcje, ograniczenia bazy, blokady oraz kontrola wersji; testy ostatniego miejsca i równoległych operacji. |
| N03 | Istotne decyzje i zmiany są możliwe do prześledzenia. | Historia karnetu i wydarzenia, audit oraz rewizje rozliczeń z autorem i czasem. |
| N04 | Problemy kanału powiadomień są obsługiwane niezależnie od zatwierdzonej operacji biznesowej. | Obsługa zdarzeń po commicie, trwały rejestr publikacji i ponowienia wysyłki. |
| N05 | Środowisko daje się odtworzyć na podstawie konfiguracji projektu. | Wersjonowane zależności, migracje Flyway, Docker Compose i Terraform. |
| N06 | Zmiany w systemie podlegają kontroli jakości. | Testy backendu i klientów, test granic modułów, analiza statyczna i kontrole CI. |

Mechanizmy bezpieczeństwa opisano w [Security](Security), zasady spójności w [modelu bazy](Database-model) i [procesach modułów](Module-workflows), a polecenia i scenariusze w [strategii testów](Testing-and-quality).

## Przykład działania całości

Administrator przygotowuje usługę, karnet i terminy zajęć. Klient wybiera swój profil lub profil dziecka i zapisuje właściwą osobę. System sprawdza warunki, rezerwuje miejsce i zapisuje zmianę wejścia. Trener widzi uczestników w grafiku i oznacza odbycie zajęć. Administrator może później przejrzeć frekwencję, historię zmian i zestawienie pracy kadry.

Takie przebiegi dla klienta, trenera i administratora przedstawiają [scenariusze demonstracyjne](Demonstration). Zakres rozszerzeń opisano w [dalszym rozwoju](Limitations-and-roadmap).
