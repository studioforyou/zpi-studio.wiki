# Słownik pojęć i skrótów

## Pojęcia domenowe

| Pojęcie | Znaczenie w StudioForYou |
| --- | --- |
| Konto (`account`) | Dostęp do aplikacji i tożsamość aktora operacji; ma status i role. |
| Tożsamość Firebase | Użytkownik dostawcy logowania. Jest powiązany z kontem przez `identity_link`. |
| Profil uczestnika (`customer_profile`) | Osoba korzystająca z usług; może istnieć bez własnego konta, np. dziecko. |
| Opiekun (`guardian`) | Osoba uprawniona do działania za profil dziecka; operację wykonuje nadal ze swojego konta. |
| Profil kadry (`staff_profile`) | Dane pracownika/trenera używane w grafiku i powiązanych procesach. |
| Podopieczny (`trainee`) | Uczestnik powiązany z trenerem aktywnym przypisaniem. Nie jest osobnym rodzajem konta. |
| Rodzaj usługi (`service_type`) | Definicja treningu lub zajęć, z warunkami i ustawieniami. |
| Stała grupa (`training_group`) | Skład uczestników i powiązane serie. Członkostwo nie jest rezerwacją konkretnego terminu. |
| Seria (`recurrence_series`) | Wzorzec cyklicznego planowania i jego kolejne wystąpienia. |
| Termin / instancja (`schedule_event`) | Konkretne datowane wydarzenie z salą, kadrą, pojemnością i stanem. |
| Rezerwacja (`reservation`) | Udział konkretnego uczestnika w konkretnym terminie. |
| Lista rezerwowa (`waitlist`) | Oczekiwanie na miejsce; może prowadzić do automatycznego zapisu albo oferty wymagającej potwierdzenia. |
| Polityka zapisów (`booking_policy`) | Reguły czasu zapisu/anulowania i kolejki dla właściwego kontekstu. |
| Produkt karnetu (`pass_product`) | Definicja oferty, przeznaczenia i dozwolonych usług. |
| Wariant produktu (`pass_product_variant`) | Konkretna cena, liczba wejść i ważność oferty. |
| Karnet uczestnika (`customer_pass`) | Rzeczywiste uprawnienie przypisane osobie, z ważnością i stanem wejść. |
| Ledger karnetu (`pass_ledger`) | Historia zdarzeń wpływających na ewidencję uprawnienia. Nie zastępuje rezerwacji. |
| Odróbka (`makeup_credit`) | Odrębne uprawnienie przyznane zgodnie z polityką; ma stan i termin wykorzystania. |
| Niezgodność / spór (`training_dispute`) | Zgłoszenie dotyczące personalnego treningu i jego rozliczenia, rozpatrywane przez administratora. |
| Rozliczenie treningu | Stan ewidencji wejścia dla udziału. Nie oznacza wypłaty wynagrodzenia trenerowi. |
| Rozliczenie miesięczne | Zapisana podstawa godzin osoby, uzgodniona kwota i historia rewizji. |
| Wypłata w systemie | Ewidencja wykonanej poza aplikacją płatności. Nie jest poleceniem przelewu. |
| Zastępstwo (`substitution`) | Proces przejęcia prowadzenia terminu przez uprawnioną i dostępną osobę. |
| Nieobecność (`time_off`) | Przedział niedostępności kadry z decyzją i planem obsługi terminów. |
| Powiadomienie `IN_APP` | Komunikat przeznaczony do skrzynki w aplikacji. |
| `PUSH` | Próba dostawy na systemowy ekran urządzenia przez FCM. |
| Ogłoszenie (`announcement`) | Komunikat administratora do określonych uprawnionych odbiorców. |
| Snapshot | Zachowana kopia danych z określonego momentu, np. podstawa zatwierdzonego rozliczenia. |
| Audit | Historia wybranych operacji i ich autorów; nie uniwersalny zapis każdego odczytu. |

## Skróty techniczne

| Skrót | Rozwinięcie i zastosowanie |
| --- | --- |
| ADR | Architecture Decision Record — zapis wyboru architektonicznego i jego konsekwencji. |
| API / REST | Interfejs HTTP udostępniający operacje i dane aplikacji. |
| DTO | Data Transfer Object — jawny kształt wymiany danych, oddzielony od encji bazy. |
| JWT / ID token | Podpisany token tożsamości używany do uwierzytelnienia żądania. |
| OIDC | OpenID Connect — mechanizm użyty m.in. dla tożsamości Cloud Scheduler. |
| RBAC | Dostęp wynikający z ról; w projekcie uzupełniony uprawnieniami i relacjami do zasobów. |
| FCM / APNs | Firebase Cloud Messaging / Apple Push Notification service — usługi dostarczania push. |
| GCP / GCS | Google Cloud Platform / Google Cloud Storage. |
| IAM | Identity and Access Management — uprawnienia usług chmurowych. |
| CI / CD | Automatyczne kontrole zmian / proces wdrożenia. |
| JPA / JDBC | Mechanizmy dostępu do danych używane w backendzie. |
| UTC / DST | Wspólny punkt odniesienia czasu / sezonowa zmiana czasu. |
| PITR | Point-in-time recovery — odtwarzanie bazy do wybranej chwili w dostępnym oknie. |
| RTO / RPO | Docelowy czas odtworzenia / dopuszczalny zakres utraty danych; nie są tu ustalonym SLA projektu. |
| MUST / SHOULD / LATER / IDEA | Kategorie porządkujące zakres; sposób użycia w tej dokumentacji opisuje [Project-scope](Project-scope). |

Pełne powiązanie pojęć z tabelami i statusami: [model domeny](Domain-model-and-modules) i [baza danych](Database-model).
