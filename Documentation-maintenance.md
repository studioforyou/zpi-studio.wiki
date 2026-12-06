# Utrzymywanie dokumentacji

## Źródła prawdy

Dokumentacja opisuje nazwany commit i jawnie podaje datę przeglądu. Reguła działania wynika z kodu, kontraktu i testów tej wersji. Backlog wyjaśnia potrzebę i uzgodniony zakres; historyczny pomysł lub zamknięte issue nie jest sam w sobie dowodem implementacji.

Wiki łączy opis projektu. README komponentów służą szczegółom uruchomienia i narzędzi. W razie rozbieżności należy sprawdzić konfigurację i kod, poprawić właściwe źródło oraz wskazać zmianę w review. Nie utrzymywać drugiej, sprzecznej specyfikacji endpointów obok OpenAPI.

## Kiedy zmienić którą stronę

| Rodzaj zmiany | Dokumentacja do przeglądu |
| --- | --- |
| Nowa potrzeba lub ograniczenie zakresu | Project-scope, Requirements-traceability, Limitations-and-roadmap. |
| Nowy moduł, przeniesienie odpowiedzialności lub zależność | Architecture, Backend-modules, Module-contracts, ADR-Decisions. |
| Migracja i nowa tabela | Database-model, odpowiedzialność w Backend-modules, Database-instructions. |
| Zmiana reguły rezerwacji/rozliczenia | Business-workflows, Module-workflows, Reporting-and-settlements i testy. |
| Kontroler, DTO albo kod błędu | API-Convention, ponownie wygenerowany API-catalogue, API-Error-codes. |
| Zmiana routingu lub ekranu | Mobile-application / Admin-application, Demonstration. |
| Powiadomienie lub jego preferencje | Notifications, Security, Operations. |
| Zmiana środowiska, wersji narzędzi lub pipeline | Local-development, Infrastructure, CI-CD-process, Testing-and-quality. |

## Sposób aktualizacji

1. Ustalić docelowy commit i przeczytać zmianę z testami. Nie dokumentować otwartego PR-a jako części maina.
2. Zmienić opis skutku i reguły, a nie tylko dopisać nazwę nowego pliku.
3. Zaktualizować diagramy, przykłady, ograniczenia i odnośniki. Linki do kodu wiązać z tym samym SHA co opisywana wersja.
4. Sprawdzić nawigację, wielkość liter slugów, tabele, bloki kodu, schematy Mermaid i adresy źródeł.
5. Oznaczyć, jakie kontrole rzeczywiście wykonano. Test oparty o atrapę nie staje się testem produkcyjnej integracji.
6. Powiązać zmianę Wiki z odpowiednim PR-em/issue. Po scaleniu większej zmiany odświeżyć informacje o wersji w odpowiednich rozdziałach i katalogach API oraz bazy danych.

Strony o stabilnych adresach zachowują swoje slugi, np. `Backend-modules` i `API-Convention`. Tytuł może być polski, a identyfikatory API i kod pozostają angielskie. Zmiana nazwy pliku Wiki może zepsuć zewnętrzne odnośniki z README; preferować zachowanie adresu.

## Rejestr weryfikacji

Wyniki kontroli tej wersji zestawiono na stronie [Testing-and-quality](Testing-and-quality). Należy odróżniać: istnienie testu w repozytorium, wynik uruchomienia lokalnego, wynik CI określonego commita i akceptację na prawdziwym urządzeniu.

Stan materiałów uczelnianych jest opisany w [ZPI-documentation-guide](ZPI-documentation-guide). Potwierdzenie odbioru przez zespół i złożenia dokumentacji nie powinno być dopisywane automatycznie przez samą publikację Wiki.

## Współpraca

Format nazw gałęzi, commitów i PR-ów określają [konwencje repozytorium](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/NAMING_CONVENTIONS.md) i [workflow](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/WORKFLOW.md). Dokumentację projektową w tej Wiki przygotowano po polsku zgodnie z zakresem tego opracowania. Odrębne [Shared-context](Shared-context) i [AI-context](AI-context) pozostają przewodnikami współpracy i nie są opisem architektury ani instrukcją użytkownika.
