# Rejestr decyzji architektonicznych

Rejestr wyjaśnia wybory technologiczne i reguły organizujące system. Każda decyzja łączy rozwiązanie z jego uzasadnieniem i konsekwencjami dla danych, klientów lub utrzymania aplikacji.

## Decyzje podstawowe

| ID | Decyzja | Uzasadnienie i konsekwencje | Powiązane źródła |
| --- | --- | --- | --- |
| ADR-001 | Modularny monolit. | Jeden backend i wspólna baza pozwalają obsługiwać powiązane operacje studia w jednej transakcji. Moduły wyznaczają granice kodu we wspólnym procesie. | [Architektura](Architecture), [Moduły backendu](Backend-modules) |
| ADR-002 | Java 21, Spring Boot i Spring Modulith. | Spring zapewnia mechanizmy bezpieczeństwa, transakcji, walidacji i testowania. Modulith kontroluje zależności klas i utrwala publikacje do listenerów transakcyjnych. | [pom.xml](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/pom.xml) |
| ADR-003 | PostgreSQL i wersjonowane migracje Flyway. | Relacje, indeksy i ograniczenia chronią reguły danych. Kolejne migracje odtwarzają rozwój schematu; zastosowaną migrację pozostawia się bez zmian, a poprawkę wprowadza następną. | [Model bazy](Database-model), [Obsługa bazy](Database-instructions) |
| ADR-004 | GCP: Cloud Run, Cloud SQL i Secret Manager. | Zarządzane usługi obsługują uruchamianie backendu, bazę i sekrety. Skalowanie do zera ogranicza zużycie zasobów, a zadania okresowe wyzwala Cloud Scheduler. Konfiguracja wdrożenia obejmuje stage; środowisko prod wymaga odrębnego przygotowania. | [Infrastruktura](Infrastructure) |
| ADR-005 | Flutter dla mobile i React dla panelu. | Wspólny backend obsługuje interfejsy dostosowane do różnych odbiorców. Każdy klient ma własny routing, zarządzanie stanem i proces budowania. | [Aplikacja mobilna](Mobile-application), [Panel administratora](Admin-application) |
| ADR-006 | Firebase Authentication i Firebase Cloud Messaging. | Firebase Authentication obsługuje hasła i ID tokeny. Backend mapuje tożsamość na konto studia i rozstrzyga status, role, uprawnienia oraz relacje. FCM odpowiada za transport push. | [Bezpieczeństwo](Security), [wprowadzenie Firebase](https://github.com/studioforyou/zpi-studio/pull/199) |
| ADR-007 | Monorepo. | Backend, klienci i infrastruktura są wersjonowane razem. Filtry ścieżek workflowów uruchamiają kontrole właściwe dla zmienionej części projektu. | [Proces CI/CD](CI-CD-process) |
| ADR-008 | REST/JSON i code-first OpenAPI. | DTO i kody błędów tworzą kontrakt wspólny dla klientów. OpenAPI jest generowane z uruchomionego kodu, dzięki czemu opis endpointów wynika z ich implementacji. | [Konwencje API](API-Convention), [Katalog API](API-catalogue) |
| ADR-009 | Zawartość plików poza bazą: LOCAL/GCS. | PostgreSQL przechowuje metadane i powiązania, a storage treść. Backend autoryzuje pobranie. Kopie zapasowe i odtwarzanie muszą obejmować osobno bazę i zawartość plików. | [Bezpieczeństwo](Security), [Operacje](Operations) |
| ADR-010 | Deklaracja infrastruktury w Terraform. | Konfiguracja stage jest wersjonowana razem z aplikacją. Stan Terraform i wartości sekretów podlegają osobnej ochronie. Walidacja sprawdza konfigurację, plan przedstawia zmiany, a apply wykonuje wdrożenie. | [Infrastruktura](Infrastructure) |
| ADR-011 | Oddzielne identyfikatory konta i profili. | Konto identyfikuje aktora operacji, profil uczestnika osobę korzystającą z zajęć, a profil kadry pracownika. Opiekun używa własnego konta do działania za profil dziecka. | [Model domenowy](Domain-model-and-modules), [AccountLookup](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/AccountLookup.java) |
| ADR-012 | Jawna odpowiedzialność modułów i publiczne kontrakty. | Pakiety wewnętrzne i test architektury kontrolują zależności Javy. Moduły współdzielą schemat bazy; bezpośrednie odczyty tabel kilku obszarów pozostają sprzężeniem wymagającym osobnego przeglądu. | [Moduły backendu](Backend-modules), [Kontrakty](Module-contracts) |

## Decyzje dotyczące reguł i spójności danych

### ADR-013 - saldo karnetu i historia zamiast samej liczby wejść

**Rozwiązanie:** `customer_pass` przechowuje uprawnienie, a `pass_ledger` zapisuje operacje zmieniające saldo i ważność. Odróbka jest osobnym uprawnieniem ze źródłowym karnetem, zakresem usług i warunkami ważności.

**Uzasadnienie i konsekwencje:** saldo musi być możliwe do wyjaśnienia na podstawie operacji. Odwołanie, korekta i rozstrzygnięcie sporu aktualizują uprawnienie razem z jego historią, w ramach właściwej transakcji. Szczegóły: [Model bazy](Database-model), [Procesy](Module-workflows).

### ADR-014 - zdarzenie biznesowe i powiadomienie mają różne momenty wykonania

**Rozwiązanie:** wymagane skutki domenowe wykonują się synchronicznie w transakcji. Powiadomienia push korzystają z asynchronicznej obsługi po zatwierdzeniu, rejestru publikacji i historii prób dostawy.

**Uzasadnienie i konsekwencje:** dostępność FCM pozostaje niezależna od powodzenia rezerwacji; nieukończoną wysyłkę można ponowić. Zaproszenie e-mail ma inną semantykę: wysyłka jest synchroniczna i jej błąd wycofuje zapis zaproszenia. Zasady ponowień i możliwych duplikatów: [Powiadomienia](Notifications). Kolejność listenerów: [Procesy](Module-workflows).

### ADR-015 - współbieżność rozstrzygana na backendzie i w bazie

**Rozwiązanie:** wersje obiektów wykrywają nieaktualną edycję, blokady chronią operacje równoległe, ograniczenia unikalności zabezpieczają dane, a identyfikatory operacji rozpoznają zgodne ponowienia w procesach rozliczeń.

**Uzasadnienie i konsekwencje:** dostępne miejsce lub skutek odwołania mogą zmienić się między podglądem a zapisem. Backend ponawia walidację, a konflikt wymaga odświeżenia danych i ponownej decyzji użytkownika. Szczegóły: [Model bazy](Database-model), [Konwencje API](API-Convention).

### ADR-016 - czas zdarzenia i lokalny dzień studia

**Rozwiązanie:** terminy są chwilami czasu, a strefa studia określa lokalne daty, reguły cykliczne i granice okresów raportowych.

**Uzasadnienie i konsekwencje:** wynik raportu ma pozostać spójny dla użytkowników różnych urządzeń i przy zmianie czasu. Miesiąc wyznacza strefa studia. Poszczególne raporty osobno określają, czy uwzględniają wydarzenia rozpoczęte, czy dopiero zakończone. Definicje: [Raporty i rozliczenia](Reporting-and-settlements).

### ADR-017 - utrwalona podstawa rozliczenia i ręczna ewidencja wypłat

**Rozwiązanie:** raport bieżący wynika z grafiku. Zatwierdzone rozliczenie zapisuje zestawienie godzin i uzgodnioną kwotę. Korekta dopisuje rewizję, wypłata wpis ewidencji, a odwrócenie wypłaty osobny powiązany wpis.

**Uzasadnienie i konsekwencje:** zaakceptowana podstawa i historia decyzji pozostają trwałe po zmianie grafiku. Administrator ewidencjonuje płatności wykonane poza aplikacją; podatki i przelewy obsługuje odrębnie. Szczegóły: [Raporty i rozliczenia](Reporting-and-settlements), [implementacja w #307](https://github.com/studioforyou/zpi-studio/pull/307), [migracja V32](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V32__trainer_settlements.sql).

## Zmiana decyzji

Zmiana decyzji wymaga opisania przyczyny, rozważonych alternatyw oraz wpływu na dane, klientów, migracje i wdrożenie. Nowy wpis wskazuje decyzję, którą zastępuje, aby zachować historię rozwoju architektury. Kierunki dalszych zmian: [Ograniczenia i rozwój](Limitations-and-roadmap).
