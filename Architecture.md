# Architektura systemu

## Kontekst i kontenery

StudioForYou składa się z aplikacji mobilnej, panelu administratora i wspólnego backendu, rozwijanych w jednym repozytorium. Backend jest **modularnym monolitem**: jedna aplikacja Spring Boot zawiera reguły biznesowe podzielone na moduły i jest wdrażana jako całość. Cloud Run może uruchomić kilka jej instancji. Moduły współpracują przez publiczne typy Javy i zdarzenia, korzystając ze wspólnej bazy PostgreSQL.

```mermaid
flowchart TB
    C["Klient, opiekun, trener"] --> M["Aplikacja Flutter"]
    A["Administrator studia"] --> W["Panel React"]
    M -->|"Firebase SDK: logowanie"| F["Firebase Authentication"]
    W -->|"Firebase SDK: logowanie"| F
    M -->|"REST JSON + Firebase ID token"| B["Spring Boot / Spring Modulith"]
    W -->|"REST JSON + Firebase ID token"| B
    B -->|"JDBC / JPA, transakcje"| D[("PostgreSQL")]
    B -->|"Autoryzowany odczyt i zapis plików"| S["LOCAL albo prywatny GCS"]
    B -->|"Powiadomienia PUSH"| P["Firebase Cloud Messaging"]
    P --> M
    B -->|"Zaproszenia"| E["LOG albo Brevo"]
    J["Cloud Scheduler"] -->|"Google OIDC, osobny łańcuch zabezpieczeń"| B
```

Klienci logują się przez Firebase Authentication, a następnie przesyłają ID token do backendu. Backend autoryzuje dostęp do danych domenowych i załączników. PostgreSQL i prywatne pliki są dostępne przez warstwę aplikacji, bez bezpośredniego udostępniania ich klientom.

## Technologia i odpowiedzialność

| Część | Rola | Główne mechanizmy |
| --- | --- | --- |
| `backend/` | Reguły biznesowe, autoryzacja, API i zadania okresowe. | Java 21, Spring Boot 4.1.1, Spring Modulith 2.1.1, Spring Security, JPA i JdbcClient, Flyway, springdoc. |
| `mobile/` | Interfejs klienta/opiekuna i trenera. | Flutter/Dart, Riverpod, GoRouter, Dio, Firebase SDK, lokalizacje. |
| `web/` | Administracja jednym studiem. | React/TypeScript, Vite, Mantine, TanStack Query, Firebase SDK, Vitest. |
| `infrastructure/` | Deklaracja środowiska chmurowego. | Terraform, Cloud Run, Cloud SQL, GCS, Secret Manager, Scheduler i IAM. |
| `scripts/` i `docs/` | Pomoc w utrzymaniu bazy i wspólne zasady zespołu. | Kontrola numerów migracji/seedów, skrypty SQL, konwencje współpracy. |

Wersje narzędzi i bibliotek są określone w plikach zależności, plikach blokad i workflowach. Odtwarzalne środowisko korzysta z tych wersji i poleceń opisanych w [Uruchomieniu lokalnym](Local-development).

## Struktura backendu

Backend ma **18 modułów/obszarów**: `identity`, `customer`, `staff`, `offering`, `trainings`, `scheduling`, `booking`, `membership`, `documents`, `communication`, `payments`, `reporting`, `integrations`, `configuration`, `files`, `audit`, `shared` i `system`.

Najważniejszy podział rozdziela cztery pytania:

| Pytanie | Odpowiedzialność |
| --- | --- |
| Jakie usługi, produkty i grupy prowadzi studio? | `offering` i `trainings` |
| Kiedy, gdzie i z kim odbywa się termin? | `scheduling`, z danymi kadry z `staff` |
| Kto ma rezerwację, obecność, odwołanie lub spór? | `booking` |
| Z jakiego karnetu/odróbki wynika uprawnienie i rozliczenie wejścia? | `membership` |

[Mapa modułów](Backend-modules) opisuje zakresy odpowiedzialności i dostęp do tabel. [Kontrakty](Module-contracts) określają publiczne operacje, a [procesy](Module-workflows) przedstawiają kolejność współpracy i granice transakcji.

`integrations` wyznacza granicę dalszych integracji i zawiera deklarację modułu. `reporting` oblicza raporty i utrwala miesięczne rozliczenia oraz historię wypłat we własnych tabelach.

## Typowy przebieg żądania

1. Klient Firebase uzyskuje ID token.
2. Spring Security sprawdza jego podpis, wystawcę, odbiorcę i ważność. `identity` odnajduje konto przez `identity_link` i pobiera jego bieżący status, role i uprawnienia.
3. Kontroler i usługa weryfikują dostęp do danego uczestnika lub terminu, walidują żądanie i uruchamiają przypadek użycia.
4. Reguła biznesowa korzysta z danych właściwych modułów; zapis odbywa się w transakcji i respektuje ograniczenia bazy.
5. Odpowiedź zawiera DTO, a nie encję JPA. Błąd ma ujednolicony kod i Problem Details.
6. Listenery uruchamiane po zatwierdzeniu obsługują m.in. powiadomienia. Błąd takiej wysyłki podlega ponowieniu i nie cofa zatwierdzonej rezerwacji.

Kontrolery udostępniają API, usługi koordynują reguły i transakcje, a klasy repozytoriów i `*Store` obsługują persystencję. Ten podział jest realizowany wewnątrz poszczególnych modułów jednej aplikacji.

## Transakcje, historia i czas

Rezerwacja łączy sprawdzenie terminu, dokumentów, uprawnienia i dostępności miejsca z aktualizacją ewidencji. Transakcje, blokady i ograniczenia bazy chronią przed przyznaniem tego samego miejsca lub wejścia przez równoległe żądania. Wersja obiektu wykrywa równoczesną edycję. Ochrona ponowień zależy od procesu: operacje karnetowe kontrolują przydział i dziennik, a rozliczenia pracowników używają `operationId`. API nie ma globalnego klucza idempotencji.

Historia karnetu uzasadnia zmiany uprawnienia, audyt zapisuje wybrane działania i ich autorów, a historia terminu przedstawia zmiany grafiku. Rewizja rozliczenia utrwala zatwierdzoną podstawę godzinową i kwotę. Dzięki oddzieleniu tych zapisów późniejsza zmiana grafiku pozostawia wcześniejsze rozliczenie bez zmian.

Terminy w API są chwilami czasu, a konfiguracja studia określa lokalną strefę używaną do dni, raportów i reguł cyklicznych. Raport operuje na lokalnych datach, grafik na przedziałach chwil. Następny lokalny dzień jest wyznaczany w strefie studia; przy zmianie czasu może oznaczać odstęp inny niż 24 godziny.

## Zdarzenia i praca w tle

Spring Modulith utrwala publikacje do listenerów transakcyjnych w `event_publication`, umożliwiając ponowienie nieukończonej obsługi. Zdarzenia działają wewnątrz aplikacji, bez osobnego brokera. Listenery synchroniczne wykonują wymagane skutki w transakcji wydawcy; asynchroniczne listenery powiadomień działają po jej zatwierdzeniu. Zaproszenia e-mail korzystają z odrębnej synchronicznej ścieżki, której błąd wycofuje zapis zaproszenia.

Cloud Scheduler wywołuje chroniony endpoint zadań okresowych: automatyczne odwołania zajęć, zapisy członków stałych grup, przypomnienia i ponowienia. Wygaszanie ofert kolejki ma osobny scheduler działający w procesie backendu. Jego wykonanie zależy od dostępności instancji i czasu CPU, co ma znaczenie przy skalowaniu Cloud Run do zera. Konfigurację i obsługę opisują [Operacje](Operations) i [Powiadomienia](Notifications).

## Dostęp do danych i granice modułów

Publiczne kontrakty i pakiety wewnętrzne wyznaczają odpowiedzialność modułów. **Wspólny schemat i użytkownik PostgreSQL nie izolują dostępu do tabel.** Część zapytań odczytuje dane kilku obszarów, wiążąc kod ze strukturą cudzych tabel. Konkretne zależności i ich właścicieli opisują [Moduły backendu](Backend-modules).

`ModuleArchitectureTest` kontroluje wykrywanie modułów, granice typów i cykle zależności Javy. Zapytania SQL i odpowiedzialność za tabele pozostają poza zakresem tej kontroli. Zmiany persystencji wymagają osobnego przeglądu kontraktów i testów procesów.

Rozwój granic modułów musi zachować spójność rezerwacji, karnetów, grafiku i zdarzeń oraz kolejność blokad. System obsługuje jedno studio w jednym wdrażanym backendzie. Dalsze rozszerzenia architektury są opisane w [Ograniczeniach i kierunkach rozwoju](Limitations-and-roadmap).

## Źródła

- [Konfiguracja backendu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml), [pom.xml](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/pom.xml).
- [Moduły Java](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend), [test architektury](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/ModuleArchitectureTest.java).
- [SecurityConfig](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/SecurityConfig.java), [konwerter Firebase](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/FirebaseJwtAuthenticationConverter.java).
- [Klienci i infrastruktura](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf).
