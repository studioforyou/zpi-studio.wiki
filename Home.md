# StudioForYou — dokumentacja projektowa

StudioForYou wspiera codzienną pracę studia treningowego: planowanie zajęć, obsługę klientów i ich dzieci, karnety, rezerwacje, pracę trenerów oraz komunikację i rozliczenia. Klient i trener korzystają z aplikacji mobilnej, a administrator studia z panelu webowego. Oba interfejsy pracują na jednym API i jednej bazie.

**Wersja opisana:** `main`, commit [22b98bc](https://github.com/studioforyou/zpi-studio/commit/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), stan na **6 grudnia 2026 r.** Dokumentacja jest związana z [#176](https://github.com/studioforyou/zpi-studio/issues/176). Opisuje kod z tej wersji, a nie zawartość wszystkich gałęzi rozwojowych.

## Od czego zacząć

| Potrzebujesz… | Przeczytaj |
| --- | --- |
| Zrozumieć problem, odbiorców i dostarczony zakres | [Cel i wymagania](Project-scope) |
| Przejrzeć dokumentację w układzie wymaganym na ZPI | [Mapa dokumentacji ZPI](ZPI-documentation-guide) |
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

## Ważne granice obecnej wersji

System ma rozbudowane działające przepływy, ale nie każda pozycja pierwotnego modelu jest wdrożoną funkcją. Zakup karnetu wykorzystuje **symulowaną płatność**. Rozliczenia pracowników zapisują uzgodnione kwoty i historię wypłat, lecz **nie wykonują przelewów**. Terraform i automatyczny deployment opisują obecnie środowisko **stage**.

PR [#303](https://github.com/studioforyou/zpi-studio/pull/303) z kalendarzem zewnętrznym i PR [#312](https://github.com/studioforyou/zpi-studio/pull/312) ze zmianą panelu webowego pozostają poza opisywanym commitem. Natomiast raporty i rozliczenia [#307](https://github.com/studioforyou/zpi-studio/pull/307), stałe grupy [#308](https://github.com/studioforyou/zpi-studio/pull/308), preferencje powiadomień [#310](https://github.com/studioforyou/zpi-studio/pull/310) i redesign klienta mobilnego [#311](https://github.com/studioforyou/zpi-studio/pull/311) są już w nim uwzględnione.

## Źródła i sposób czytania

Kod, migracje i konfiguracja wskazanego commita są podstawą opisu implementacji. Linki źródłowe prowadzą do tej wersji, dlatego pozostają sprawdzalne po następnych zmianach. Backlog dokumentuje potrzeby i przebieg pracy; sam status zamkniętego issue nie zastępuje testu akceptacyjnego. [Rejestr ograniczeń](Limitations-and-roadmap) oddziela braki implementacji, ograniczenia środowiska oraz zgłoszenia wymagające ponownej weryfikacji.

README poszczególnych komponentów i [zasady współpracy](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs) pozostają źródłami szczegółów narzędziowych. Wiki łączy je w całościowy opis projektu i wskazuje rozbieżności zamiast powtarzać nieaktualne instrukcje.
