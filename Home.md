# StudioForYou - dokumentacja projektowa

StudioForYou wspiera codzienną pracę studia treningowego: planowanie zajęć, obsługę klientów i ich dzieci, karnety, rezerwacje, pracę trenerów oraz komunikację i rozliczenia. Klient i trener korzystają z aplikacji mobilnej, a administrator studia z panelu webowego. Oba interfejsy pracują na jednym API i jednej bazie.

## Od czego zacząć

| Potrzebujesz… | Przeczytaj |
| --- | --- |
| Zrozumieć problem, odbiorców i dostarczony zakres | [Cel i wymagania](Project-scope) |
| Przejrzeć dokumentację według szablonu ZPI | [Mapa dokumentacji ZPI](ZPI-documentation-guide) |
| Uruchomić projekt od zera | [Uruchomienie lokalne](Local-development) |
| Zrozumieć budowę systemu | [Architektura](Architecture), [decyzje](ADR-Decisions) |
| Zmienić backend lub schemat danych | [Moduły backendu](Backend-modules), [model bazy](Database-model), [kontrakty](Module-contracts) |
| Zintegrować klienta z API | [Konwencje API](API-Convention), [katalog operacji](API-catalogue), [kody błędów](API-Error-codes) |
| Zobaczyć, jak przeprowadzić typowe zadania | [Przepływy użytkowników](Business-workflows), [scenariusze demonstracyjne](Demonstration) |
| Utrzymać wdrożenie i rozwiązywać awarie | [Infrastruktura](Infrastructure), [CI/CD](CI-CD-process), [operacje](Operations) |
| Ocenić gotowość i jakość rozwiązania | [Testy](Testing-and-quality), [ograniczenia i rozwój](Limitations-and-roadmap) |

## Zawartość

### Produkt i działanie

- [Cel, zakres i wymagania](Project-scope) oraz [powiązanie wymagań z backlogiem](Requirements-traceability).
- [Pojęcia domenowe i model systemu](Domain-model-and-modules), [słownik i skróty](Glossary).
- [Aplikacja mobilna](Mobile-application), [panel administratora](Admin-application).
- [Przepływy użytkowników](Business-workflows), [raporty i rozliczenia](Reporting-and-settlements).
- [Powiadomienia i komunikacja](Notifications).

### Projekt techniczny

- [Architektura i granice systemu](Architecture), [rejestr decyzji](ADR-Decisions).
- [Moduły i odpowiedzialność za dane](Backend-modules), [kontrakty modułów](Module-contracts), [współpraca modułów](Module-workflows).
- [Baza danych](Database-model), [migracje i dane testowe](Database-instructions).
- [API](API-Convention), [katalog operacji](API-catalogue), [błędy](API-Error-codes), [bezpieczeństwo](Security).

### Uruchomienie i utrzymanie

- [Środowisko lokalne](Local-development), [infrastruktura](Infrastructure), [CI/CD](CI-CD-process).
- [Testy i jakość](Testing-and-quality), [runbook operacyjny](Operations).
- [Demonstracja produktu](Demonstration), [ograniczenia i dalszy rozwój](Limitations-and-roadmap).
- [Zasady aktualizacji dokumentacji](Documentation-maintenance).

## Praca z repozytorium

[Repozytorium StudioForYou](https://github.com/studioforyou/zpi-studio) zawiera wszystkie części systemu:

| Katalog | Zawartość |
| --- | --- |
| [backend/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend) | API, logika biznesowa, migracje i testy backendu. |
| [mobile/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile) | Aplikacja Flutter dla klientów i trenerów. |
| [web/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web) | Panel administratora studia. |
| [infrastructure/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure) | Konfiguracja infrastruktury i środowisk. |
| [scripts/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/scripts) | Narzędzia pomocnicze do pracy z projektem i bazą danych. |
| [docs/](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs) | Zasady współpracy i konwencje zespołu. |

Pierwsze uruchomienie opisuje [instrukcja lokalna](Local-development). README w poszczególnych katalogach zawierają komendy i ustawienia danego komponentu, a Wiki wyjaśnia jego działanie i powiązania z resztą systemu.

Zadania i błędy są w [Issues](https://github.com/studioforyou/zpi-studio/issues), a zmiany do przeglądu w [Pull requests](https://github.com/studioforyou/zpi-studio/pulls). Przed rozpoczęciem pracy zapoznaj się z [konwencjami nazewnictwa](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/NAMING_CONVENTIONS.md) i [zasadami pracy nad zmianami](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/WORKFLOW.md).
