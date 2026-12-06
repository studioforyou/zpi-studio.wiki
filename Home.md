# StudioForYou

StudioForYou to system do zarządzania studiem treningowym. Łączy grafik zajęć, rezerwacje, karnety, pracę trenerów i komunikację ze studiem. Klienci i trenerzy korzystają z aplikacji mobilnej, a administratorzy z panelu webowego.

Klient może zapisywać siebie i swoje dzieci na zajęcia, korzystać z karnetów i kontaktować się z trenerem. Trener prowadzi grafik, obsługuje podopiecznych, oznacza obecność i organizuje zastępstwa. Administrator zarządza ofertą, użytkownikami i zajęciami oraz przygotowuje raporty i rozliczenia.

## Dokumentacja

| Obszar | Rozdziały |
| --- | --- |
| Cel i funkcje systemu | [Cel, zakres i wymagania](Project-scope), [pojęcia domenowe](Domain-model-and-modules) |
| Korzystanie z aplikacji | [Aplikacja mobilna](Mobile-application), [panel administratora](Admin-application), [przebieg typowych zadań](Business-workflows) |
| Budowa rozwiązania | [Architektura](Architecture), [decyzje projektowe](ADR-Decisions), [moduły backendu](Backend-modules) |
| Dane i integracja | [Model bazy danych](Database-model), [API](API-Convention), [bezpieczeństwo](Security) |
| Uruchomienie i wdrożenie | [Środowisko lokalne](Local-development), [infrastruktura](Infrastructure), [CI/CD](CI-CD-process) |
| Testowanie i demonstracja | [Testy i jakość](Testing-and-quality), [scenariusze demonstracyjne](Demonstration) |
| Utrzymanie i rozwój | [Diagnostyka](Operations), [ograniczenia i dalszy rozwój](Limitations-and-roadmap) |

Szczegółowe katalogi API, błędów i wymagań oraz [słownik pojęć](Glossary) znajdują się w materiałach uzupełniających w menu bocznym.

## Repozytorium

Wszystkie części systemu znajdują się w [jednym repozytorium](https://github.com/studioforyou/zpi-studio).

| Katalog | Zawartość |
| --- | --- |
| [backend/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend) | API, reguły biznesowe, migracje bazy i testy backendu. |
| [mobile/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile) | Aplikacja Flutter dla klientów i trenerów. |
| [web/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web) | Panel administratora studia. |
| [infrastructure/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure) | Konfiguracja infrastruktury chmurowej. |
| [scripts/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/scripts) | Narzędzia pomocnicze do pracy z projektem i bazą danych. |
| [docs/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs) | Zasady współpracy i konwencje zespołu. |

Pierwsze uruchomienie opisuje [instrukcja lokalna](Local-development). README poszczególnych komponentów zawierają ich komendy i ustawienia. Zadania i błędy są prowadzone w [Issues](https://github.com/studioforyou/zpi-studio/issues), a zmiany przechodzą przegląd w [Pull requests](https://github.com/studioforyou/zpi-studio/pulls). Sposób pracy określają [workflow](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/WORKFLOW.md) i [konwencje nazewnictwa](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/NAMING_CONVENTIONS.md).
