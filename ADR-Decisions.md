# Rejestr decyzji architektonicznych

## Jak czytać rejestr

Rejestr zachowuje identyfikatory pierwotnych decyzji i aktualizuje ich opis do implementacji na `main 22b98bc`. Status **zrealizowana** znaczy, że rozwiązanie można wskazać w kodzie lub konfiguracji. Nie jest deklaracją, że zespół podpisał nowy dokument decyzyjny w podanej dacie.

Starsze wersje Wiki są dostępne w historii strony. W szczególności pierwotne ADR-006 mówiło o własnej autentykacji backendu i FCM wyłącznie do push; późniejszy kod zastąpił tę część założenia logowaniem Firebase. Zachowanie starego opisu bez wyjaśnienia prowadziłoby do dokumentowania nieistniejących endpointów `/auth`.

## Decyzje podstawowe

| ID | Rozwiązanie i status | Uzasadnienie techniczne i konsekwencje | Dowód |
| --- | --- | --- | --- |
| ADR-001 | Modularny monolit - zrealizowana. | Jeden backend i wspólna baza pozwalają obsługiwać silnie powiązane operacje studia w transakcjach. Granice modułów porządkują kod, ale nie są izolacją sieciową lub osobnymi bazami. | [Architecture](Architecture), [Backend-modules](Backend-modules) |
| ADR-002 | Java 21, Spring Boot i Spring Modulith - zrealizowana. | Wykorzystano mechanizmy bezpieczeństwa, transakcji, walidacji i testowania Spring; Modulith kontroluje zależności klas i rejestruje publikacje zdarzeń. | [pom.xml](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/pom.xml) |
| ADR-003 | PostgreSQL i wersjonowane migracje Flyway - zrealizowana. | Relacje, indeksy i ograniczenia bazy chronią reguły danych. Zmiany schematu są odtwarzalne; uruchomionej historii nie zmienia się przez edycję dawnych migracji. | [Database-model](Database-model), [Database-instructions](Database-instructions) |
| ADR-004 | GCP: Cloud Run, Cloud SQL, Secret Manager - zrealizowana dla stage. | Zarządzane usługi zastępują ręczne utrzymanie serwera. Skalowanie do zera obniża użycie zasobów, lecz wymaga zewnętrznego wyzwalania pracy okresowej. Brak gotowej konfiguracji prod. | [Infrastructure](Infrastructure) |
| ADR-005 | Flutter dla mobile i React dla panelu - zrealizowana. | Jeden kontrakt domenowy jest używany przez interfejsy o różnych odbiorcach. Każdy klient ma własny routing, zarządzanie stanem i proces budowania. | [Mobile-application](Mobile-application), [Admin-application](Admin-application) |
| ADR-006 | Firebase Authentication i Firebase Cloud Messaging - pierwotne założenie o własnym logowaniu zostało zastąpione. | Firebase obsługuje hasła i ID tokeny; baza backendu nadal rozstrzyga status, role, uprawnienia i relacje. FCM jest transportem push, nie bazą reguł studia. | [Security](Security), [PR #199](https://github.com/studioforyou/zpi-studio/pull/199) |
| ADR-007 | Monorepo - zrealizowana. | Backend, klienci i infrastruktura są wersjonowane razem. Workflowy reagują na odpowiednie ścieżki; nie każdy commit uruchamia wszystkie pipeline'y. | [CI-CD-process](CI-CD-process) |
| ADR-008 | REST/JSON i code-first OpenAPI - zrealizowana. | DTO i kody błędów tworzą kontrakt wspólny dla klientów. Opis generowany z uruchomionego kodu ogranicza rozjazd ręcznej listy endpointów. | [API-Convention](API-Convention), [API-catalogue](API-catalogue) |
| ADR-009 | Zawartość plików poza bazą - zrealizowana jako LOCAL/GCS. | PostgreSQL przechowuje metadane; prywatny storage przechowuje treść. Backend autoryzuje pobranie. Odtworzenie bazy i odtworzenie treści to osobne problemy operacyjne. | [Security](Security), [Operations](Operations) |
| ADR-010 | Terraform - zrealizowana dla stage. | Infrastruktura ma wersjonowaną deklarację. Stan Terraform i wartości sekretów wymagają osobnej ochrony; sukces walidacji nie dowodzi wykonania wdrożenia. | [Infrastructure](Infrastructure) |
| ADR-011 | Wewnętrzny identyfikator konta oddzielony od loginu i profili - zrealizowana. | Zmiana kontaktu lub użycie profilu dziecka nie zmienia identyfikatora aktora. Konto, uczestnik i pracownik nie są jednym obiektem. | [Domain-model-and-modules](Domain-model-and-modules), [AccountLookup](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/AccountLookup.java) |
| ADR-012 | Jawna odpowiedzialność modułów i publiczne kontrakty - wdrożona częściowo. | Pakiety wewnętrzne i test architektury ograniczają zależności Javy. Idea wyłącznego dostępu właściciela do tabel nie jest w pełni egzekwowana; istnieją opisane zapytania między obszarami. | [Backend-modules](Backend-modules), [Module-contracts](Module-contracts) |

## Istotne rozwiązania utrwalone w implementacji

Poniższe wpisy porządkują rozwiązania, które pojawiły się w trakcie rozwoju. Numeracja kontynuuje rejestr; nie przypisuje autorstwa ani dat nieudokumentowanym spotkaniom zespołu.

### ADR-013 - saldo karnetu i historia zamiast samej liczby wejść

**Stan:** zrealizowana. `customer_pass` przechowuje uprawnienie, a `pass_ledger` uzasadnia jego zmiany. Odróbka jest odrębnym uprawnieniem powiązanym z warunkami źródłowymi; nie jest dowolnym dodatnim saldem.

**Konsekwencja:** odwołanie, korekta i decyzja o sporze muszą zachować spójność ewidencji. Nie należy „naprawiać” wyniku przez samą zmianę widocznego salda bez odpowiedniego procesu i historii. Źródła: [model danych](Database-model), [procesy](Module-workflows).

### ADR-014 - zdarzenie biznesowe i powiadomienie mają różne momenty wykonania

**Stan:** zrealizowana. Część listenerów działa synchronicznie w transakcji, aby utrzymać spójność domeny. Powiadomienia push są zwykle obsługiwane asynchronicznie po zatwierdzeniu, z rejestrem publikacji i historią dostawy.

**Konsekwencja:** błąd FCM nie cofa zapisu rezerwacji. Nie wolno jednak przenosić tej zasady na każdy listener: wysyłka zaproszenia e-mail jest synchroniczna i jej błąd cofa zaproszenie. Nie ma gwarancji exactly-once odczytu push na telefonie. Źródła: [Module-workflows](Module-workflows), [Notifications](Notifications).

### ADR-015 - współbieżność rozstrzygana na backendzie i w bazie

**Stan:** zrealizowana w poszczególnych procesach. Wersje obiektów, blokady, unikalności i identyfikatory operacji obsługują różne klasy konfliktu.

**Konsekwencja:** klient nie zakłada, że wcześniej pokazane wolne miejsce lub konsekwencja anulowania nadal obowiązuje. Powinien odświeżyć dane i ponowić decyzję, a nie automatycznie nadpisywać nowy stan. Źródła: [Database-model](Database-model), [API-Convention](API-Convention).

### ADR-016 - czas zdarzenia i lokalny dzień studia

**Stan:** zrealizowana. Terminy są chwilami czasu; strefa studia określa interpretację dat, reguł cyklicznych i raportów.

**Konsekwencja:** granic raportowego miesiąca nie wyznacza strefa serwera lub urządzenia. Różne raporty mogą liczyć już rozpoczęte albo dopiero zakończone wydarzenia. Źródło: [Reporting-and-settlements](Reporting-and-settlements).

### ADR-017 - utrwalona podstawa rozliczenia i ręczna ewidencja wypłat

**Stan:** zrealizowana w [#307](https://github.com/studioforyou/zpi-studio/pull/307). Raport bieżący wynika z grafiku. Zatwierdzone rozliczenie zapisuje kopię danych i uzgodnioną kwotę; korekta tworzy jawną rewizję, a wypłaty są wpisami ewidencji.

**Konsekwencja:** późniejsza zmiana grafiku nie zmienia samoczynnie zatwierdzonej podstawy. System nie oblicza podatków ani nie wysyła przelewów. Źródła: [Reporting-and-settlements](Reporting-and-settlements), [migracja V32](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V32__trainer_settlements.sql).

## Zmiana decyzji

Zmiana rozwiązania wymaga uzasadnienia, wskazania alternatyw i konsekwencji dla danych, klientów, migracji i wdrożenia. Nowy opis nie powinien usuwać informacji, co zastąpił. W tej dokumentacji potwierdzeniem zachowania są linki do kodu i testów; propozycje dalszego rozwoju są na [osobnej stronie](Limitations-and-roadmap).
