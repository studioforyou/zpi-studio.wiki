# Utrzymywanie dokumentacji

Wiki opisuje architekturę, reguły działania i obsługę projektu. README komponentów zawierają szczegóły uruchomienia i narzędzi. Kontrakt endpointów pochodzi z OpenAPI generowanego przez backend.

Dokumentację aktualizujemy razem ze zmianą funkcji, konfiguracji lub sposobu uruchomienia.

## Gdzie wprowadzić zmianę

| Zmiana w projekcie | Strony do przeglądu |
|---|---|
| Zakres funkcji lub wymaganie | [Zakres projektu](Project-scope), [Mapa wymagań](Requirements-traceability), [Dalszy rozwój](Limitations-and-roadmap) |
| Moduł, odpowiedzialność, zależność | [Architektura](Architecture), [Moduły backendu](Backend-modules), [Kontrakty](Module-contracts), [Decyzje](ADR-Decisions) |
| Schemat i migracja bazy | [Model danych](Database-model), [Instrukcje bazy](Database-instructions), [Moduły backendu](Backend-modules) |
| Reguły rezerwacji i rozliczania | [Procesy biznesowe](Business-workflows), [Przepływy modułów](Module-workflows), [Raporty i rozliczenia](Reporting-and-settlements) |
| Endpoint, DTO, kod błędu | [Konwencja API](API-Convention), [Katalog API](API-catalogue), [Kody błędów](API-Error-codes) |
| Ekran, nawigacja, uprawnienie | [Mobile](Mobile-application), [Panel](Admin-application), [Demonstracja](Demonstration), [Bezpieczeństwo](Security) |
| Powiadomienie lub kanał | [Powiadomienia](Notifications), [Bezpieczeństwo](Security), [Diagnostyka](Operations) |
| Narzędzia, środowisko, pipeline | [Uruchomienie](Local-development), [Infrastruktura](Infrastructure), [CI/CD](CI-CD-process), [Testy](Testing-and-quality) |

## Aktualizacja

1. Przeczytaj zmianę kodu, kontraktu i testów.
2. Opisz zachowanie aplikacji, reguły i sposób użycia. Uaktualnij przykłady, diagramy i ograniczenia.
3. Po zmianie API odśwież katalog operacji i błędów na podstawie OpenAPI oraz kodu obsługi błędów.
4. Po migracji uaktualnij model danych i właściciela tabeli.
5. Zaktualizuj odnośniki do kodu, wskazując commit zawierający opisywaną zmianę.
6. Sprawdź nawigację, linki, format tabel, bloki poleceń i diagramy.
7. Powiąż zmianę Wiki z PR-em lub issue, aby zespół mógł przejrzeć dokumentację razem z funkcją.

Jeśli README i Wiki podają różne polecenia lub reguły, sprawdź konfigurację i popraw oba miejsca.

## Nazwy i nawigacja

Strony zachowują stabilne angielskie adresy, np. `Backend-modules` i `API-Convention`. Nagłówki i opisy są po polsku, a identyfikatory kodu i API pozostają angielskie.

Przy dodawaniu strony uzupełnij stronę główną i pasek boczny. Przed zmianą nazwy pliku sprawdź odnośniki z Wiki i README. Wielkość liter w nazwie, np. `CI-CD-process`, musi być zgodna z adresem.

## Lista kontrolna

- Polecenia zgadzają się z konfiguracją i nazwami skryptów.
- Przykłady używają właściwego środowiska, portu i roli.
- Diagramy odpowiadają zależnościom i kolejności operacji.
- Katalog API zgadza się z kontraktem backendu.
- Nowe migracje i typy danych mają opis właściciela i zastosowania.
- Linki wewnętrzne prowadzą do istniejących stron, a linki źródłowe do właściwych plików.
- Dokumentacja używa nazw zmiennych i placeholderów zamiast haseł, tokenów i prywatnych danych.

Nazwy gałęzi, commitów i PR-ów określają [konwencje repozytorium](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/NAMING_CONVENTIONS.md) i [workflow](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/WORKFLOW.md).
