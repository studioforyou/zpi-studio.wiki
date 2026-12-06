# Architektura systemu

## Kontekst i kontenery

StudioForYou jest monorepo z dwoma klientami i wspólnym backendem. **Modularny monolit** oznacza jedną aplikację Spring Boot wdrażaną jako całość, a nie osobne mikroserwisy komunikujące się przez HTTP. Cloud Run może uruchomić kilka instancji tej aplikacji. Wewnętrzne moduły wywołują publiczne typy Javy i publikują zdarzenia.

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

Klienci kontaktują się bezpośrednio z Firebase przy logowaniu. Dane domenowe i załączniki uzyskują przez backend. Nie dostają połączenia do PostgreSQL ani publicznych adresów prywatnych plików.

## Technologia i odpowiedzialność

| Część | Rola | Główne mechanizmy |
| --- | --- | --- |
| `backend/` | Reguły biznesowe, autoryzacja, API i zadania okresowe. | Java 21, Spring Boot 4.1.1, Spring Modulith 2.1.1, Spring Security, JPA i JdbcClient, Flyway, springdoc. |
| `mobile/` | Interfejs klienta/opiekuna i trenera. | Flutter/Dart, Riverpod, GoRouter, Dio, Firebase SDK, lokalizacje. |
| `web/` | Administracja jednym studiem. | React/TypeScript, Vite, Mantine, TanStack Query, Firebase SDK, Vitest. |
| `infrastructure/` | Deklaracja środowiska chmurowego. | Terraform, Cloud Run, Cloud SQL, GCS, Secret Manager, Scheduler i IAM. |
| `scripts/` i `docs/` | Pomoc w utrzymaniu bazy i wspólne zasady zespołu. | Kontrola numerów migracji/seedów, skrypty SQL, konwencje współpracy. |

Pełne wersje rozstrzygają pliki zależności i workflowy wskazanego commita. Instrukcja [uruchomienia](Local-development) zestawia kompatybilne narzędzia; nie należy instalować przypadkowych najnowszych wersji w miejsce plików blokad.

## Struktura backendu

Backend ma **18 modułów/obszarów**: `identity`, `customer`, `staff`, `offering`, `trainings`, `scheduling`, `booking`, `membership`, `documents`, `communication`, `payments`, `reporting`, `integrations`, `configuration`, `files`, `audit`, `shared` i `system`.

Najważniejszy podział rozdziela cztery pytania:

| Pytanie | Odpowiedzialność |
| --- | --- |
| Jakie usługi, produkty i grupy prowadzi studio? | `offering` i `trainings` |
| Kiedy, gdzie i z kim odbywa się termin? | `scheduling`, z danymi kadry z `staff` |
| Kto ma rezerwację, obecność, odwołanie lub spór? | `booking` |
| Z jakiego karnetu/odróbki wynika uprawnienie i rozliczenie wejścia? | `membership` |

[Mapa modułów](Backend-modules) zawiera pełny katalog i rzeczywistą odpowiedzialność za tabele. [Kontrakty](Module-contracts) opisują publiczne operacje, a [procesy](Module-workflows) pokazują współpracę na konkretnych przykładach.

`integrations` istnieje jako zadeklarowany moduł, ale kalendarze z PR #303 nie są częścią tej wersji. `reporting` oblicza raporty i utrwala miesięczne rozliczenia oraz historię wypłat we własnych tabelach.

## Typowy przebieg żądania

1. Klient Firebase uzyskuje ID token.
2. Spring Security sprawdza jego podpis, wystawcę, odbiorcę i ważność. `identity` odnajduje konto przez `identity_link` i pobiera jego bieżący status, role i uprawnienia.
3. Kontroler i usługa weryfikują dostęp do danego uczestnika lub terminu, walidują żądanie i uruchamiają przypadek użycia.
4. Reguła biznesowa korzysta z danych właściwych modułów; zapis odbywa się w transakcji i respektuje ograniczenia bazy.
5. Odpowiedź zawiera DTO, a nie encję JPA. Błąd ma ujednolicony kod i Problem Details.
6. Zdarzenie po zatwierdzeniu może uruchomić komunikację. Awaria zewnętrznego kanału nie powinna cofać prawidłowej rezerwacji lub innej zatwierdzonej operacji.

Nie jest to osobna warstwa „API Gateway” ani rozproszona transakcja między mikroserwisami. Nazwy takie jak `*Service`, `*Store` i `*Controller` są organizacją kodu w obrębie jednej aplikacji.

## Transakcje, historia i czas

Rezerwacja łączy sprawdzenie terminu, dokumentów, uprawnienia i dostępności miejsca z aktualizacją ewidencji. Wykorzystuje transakcje i blokady tam, gdzie kilka żądań mogłoby przyznać to samo miejsce lub wejście. Wersja obiektu służy wykrywaniu równoczesnej edycji. Szczegóły różnią się między procesami; nie istnieje jeden globalny „idempotency key” dla każdego endpointu.

Historia karnetu, historia wydarzenia, audit kont i rewizje rozliczeń pełnią różne cele. Nie są jedną uniwersalną tabelą logów biznesowych. Rozliczenie zapisuje kopię podstawy, ponieważ późniejsza zmiana grafiku nie powinna samoczynnie zmieniać zatwierdzonej kwoty.

Daty zdarzeń API są chwilami czasu, a konfiguracja studia określa lokalną strefę używaną do dni, raportów i cykli. Przedział dat raportu i przedział chwil grafiku nie mają identycznego formatu. Nie należy dodawać sztywno 24 godzin tam, gdzie operacja oznacza następny lokalny dzień - zwłaszcza przy zmianie czasu.

## Zdarzenia i praca w tle

Spring Modulith utrwala publikacje zdarzeń w `event_publication`. Komunikacja może dokończyć lub ponowić obsługę niezakończonego zdarzenia. To mechanizm niezawodności wewnątrz aplikacji, nie osobny broker Kafka/RabbitMQ.

Job uruchamiany przez Cloud Scheduler obejmuje także automatyczne odwołanie zajęć i zapisy członków stałych grup, a następnie przypomnienia i ponowienia. Odmienny jest lokalny scheduler wygaszania ofert kolejki. Różnice i wpływ skalowania Cloud Run do zera opisują [Operations](Operations) i [Notifications](Notifications).

## Granice gwarancji architektonicznych

Założeniem projektu jest współpraca przez publiczne kontrakty i pozostawianie utrwalania danych wewnątrz właściciela. **Obecny kod nie realizuje pełnej izolacji SQL**: istnieją zapytania sięgające tabel innego obszaru. [Backend-modules](Backend-modules) nazywa te odstępstwa i odróżnia odpowiedzialność implementacyjną od historycznych komentarzy w V2.

`ModuleArchitectureTest` sprawdza odkryte moduły, dostępność typów i cykle zależności Javy. Nie jest skanerem zapytań SQL ani dowodem, że każdy odczyt tabeli jest zgodny z mapą własności. Oddzielna baza danych per moduł również nie jest zastosowana.

Przy rozwoju należy zachować jawne kontrakty i analizować wpływ operacji na rezerwacje, karnety i zdarzenia. Wyodrębnienie mikroserwisów, wielostudyjność czy osobny broker to możliwe kierunki, nie opis istniejącej instalacji.

## Źródła

- [Konfiguracja backendu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml), [pom.xml](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/pom.xml).
- [Moduły Java](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend), [test architektury](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/ModuleArchitectureTest.java).
- [SecurityConfig](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/SecurityConfig.java), [konwerter Firebase](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/FirebaseJwtAuthenticationConverter.java).
- [Klienci i infrastruktura](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf).
