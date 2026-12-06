# Moduły backendu

> Stan implementacji: `main`, commit [`22b98bc`](https://github.com/studioforyou/zpi-studio/commit/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026 r.

Backend jest jednym procesem Spring Boot i korzysta z jednej bazy PostgreSQL. Spring Modulith porządkuje kod na **18 modułów aplikacyjnych**. Wywołanie kontraktu innego modułu jest zwykłym wywołaniem Javy w tym procesie; nie oznacza osobnego mikroserwisu ani żądania HTTP.

Opis koncepcji biznesowych: [Model domenowy](Domain-model-and-modules). Szczegóły danych: [Model bazy](Database-model). Sposoby współpracy: [Kontrakty](Module-contracts) i [Procesy między modułami](Module-workflows).

## Granice w kodzie

Modułami są bezpośrednie podpakiety `studioforyou.pl.backend`, z deklaracją `@ApplicationModule` w `package-info.java`. Domyślnym interfejsem modułu są jego publiczne typy w pakiecie bazowym. Podpakiet `internal`, a także pozostałe nieeksportowane podpakiety, nie stanowią interfejsu dla innych modułów. `shared.api` jest dodatkowo udostępniony jako `@NamedInterface("api")`.

Nie każdy publiczny typ jest portem biznesowym: w bazowych pakietach są też rekordy danych, enumy, zdarzenia i wybrane istniejące klasy repozytoriów/HTTP. Nowy kod powinien korzystać z konkretnego kontraktu potrzebnego danemu przypadkowi użycia, zamiast przenosić encje JPA do wspólnego modelu.

**Tożsamość użytkownika pochodzi z Firebase Authentication.** Backend weryfikuje token Firebase, mapuje UID przez `identity_link` na lokalne konto i sam sprawdza jego status, role, uprawnienia oraz dostęp do konkretnego profilu. Dawny opis „Firebase wyłącznie do push” nie odpowiada obecnej implementacji.

## Katalog odpowiedzialności

Poniższa tabela opisuje bieżącą odpowiedzialność implementacyjną. Liczby obejmują również pozostawione w schemacie tabele dla niezrealizowanych części; ich status jest wyszczególniony w [modelu bazy](Database-model#elementy-schematu-bez-pełnej-implementacji).

| Moduł | Odpowiedzialność | Tabele przypisane w dokumentacji |
| --- | --- | --- |
| `identity` | Uwierzytelniony kontekst konta, mapowanie Firebase, zaproszenia, statusy, role, uprawnienia i administracja dostępem. | 10: `account`, `identity_link`, `local_credential`, `account_invitation`, `role`, `permission`, `role_permission`, `account_role`, `account_permission_override`, `account_status_change`. |
| `customer` | Uczestnicy, dzieci i opiekunowie, przypisania do trenerów, zainteresowania usługami i odczyty danych profilu. | 4: `customer_profile`, `guardianship`, `staff_assignment`, `customer_interest`. |
| `staff` | Kadra, kwalifikacje, dostępność oraz nieobecności i ich decyzje. | 5: `staff_profile`, `staff_qualification`, `trainer_availability`, `staff_time_off`, `staff_rate`. Ostatnia tabela jest rezerwą modelu. |
| `offering` | Katalog usług, produkty karnetowe, warianty cenowe i zakres usług finansowanych przez produkt. | 4: `service_type`, `pass_product`, `pass_product_variant`, `pass_product_service`. |
| `trainings` | Stałe grupy i członkostwo, karta podopiecznego i ograniczone dostępem notatki zdrowotne. | 5: `training_group`, `group_membership`, `trainee_card`, `health_note`, `trainer_note`. Ostatnia tabela nie ma odrębnej obsługi w aplikacji. |
| `scheduling` | Konkretne terminy i serie, sale, przydziały kadry, konflikty, zmiany grafiku oraz operacyjna realizacja zastępstw. | 9: `resource`, `service_type_resource`, `recurrence_series`, `schedule_event`, `event_staff`, `event_resource`, `schedule_change_notice`, `substitution_request`, `time_off_substitution`. |
| `booking` | Rezerwacje, kolejka oczekujących, obecność, odwołania, planowanie treningu z uczestnikiem i finansowaniem, spory i skutki zmian grafiku dla uczestników. | 3: `reservation`, `waitlist_entry`, `training_dispute`. |
| `membership` | Konkretne karnety uczestników, salda i dziennik zmian, zawieszenia, uprawnienia do rezerwacji i odróbki. | 5: `makeup_policy`, `customer_pass`, `pass_suspension`, `makeup_credit`, `pass_ledger`. |
| `documents` | Wersjonowane dokumenty, wymagania dla usług, akceptacje i zgody marketingowe. | 4: `document`, `document_version`, `document_service_requirement`, `document_acceptance`. |
| `communication` | Rozmowy i pliki wiadomości, ogłoszenia i szablony, skrzynka powiadomień, preferencje, urządzenia, próby dostarczenia oraz zadania powiadomień. | 13: `conversation`, `conversation_participant`, `message`, `message_attachment`, `announcement`, `announcement_template`, `notification_type`, `notification_template`, `notification_preference`, `notification`, `notification_delivery`, `device_token`, `notification_lead_time`. |
| `payments` | Zamówienie karnetu, pozycja zamówienia i symulowana płatność aktywująca karnet. | 4: `customer_order`, `order_item`, `payment`, `payment_webhook_event`. Rejestr webhooków nie oznacza działającej integracji płatniczej. |
| `reporting` | Raporty z kontraktów odczytu oraz utrwalone miesięczne rozliczenia i ewidencja wypłat kadry. | 3: `trainer_settlement`, `trainer_settlement_revision`, `trainer_payout`. |
| `integrations` | Zadeklarowana granica integracji zewnętrznych. Na opisanym `mainie` pakiet zawiera wyłącznie deklarację modułu. | 1: `calendar_feed`, bez obsługujących go endpointów na tej wersji. |
| `configuration` | Dane studia, strefa czasu, wspólne ustawienia oraz dziedziczone polityki rezerwacji i odwołań. | 2: `studio`, `booking_policy`. |
| `files` | Metadane i fizyczne przechowywanie plików lokalnie lub w GCS. Autoryzację odczytu załącznika zleca moduł rozmów. | 1: `stored_file`. |
| `audit` | Dziennik wybranych operacji i historii zmian: autor, obiekt, różnice, czas i uzasadnienie. | 1: `audit_log`. |
| `shared` | Wspólne techniczne typy API. Rejestr publikacji zdarzeń utrzymuje infrastruktura Spring Modulith. | 1 techniczna: `event_publication`. |
| `system` | Techniczne sprawdzenie API. | Brak tabel. |

Razem: **75 tabel migracji aplikacji**, w tym techniczny rejestr zdarzeń. Osobną tabelę `flyway_schema_history` tworzy Flyway. Pierwotne komentarze V2 używają też nazw `group_training` i `personal_training`; w kodzie oba obszary należą do `trainings`. Komentarz `substitution_request` w V2 wskazuje `staff`, lecz jego bieżąca obsługa jest w `scheduling`.

## Zależności implementacyjne

Kierunek `A → B` oznacza, że kod produkcyjny A importuje publiczne typy B. To mapa zależności kodu, nie lista zdalnych usług. Obejmuje również importy wspólnych DTO i typów zdarzeń.

| Moduł A | Importowane moduły B |
| --- | --- |
| `audit` | Brak. |
| `booking` | `audit`, `configuration`, `customer`, `documents`, `membership`, `offering`, `scheduling`, `shared`, `staff`, `trainings`. |
| `communication` | `booking`, `configuration`, `customer`, `documents`, `files`, `identity`, `membership`, `scheduling`, `shared`, `staff`, `trainings`. |
| `configuration` | `shared`. |
| `customer` | `audit`, `offering`, `shared`, `staff`. |
| `documents` | `customer`, `identity`, `offering`, `shared`. |
| `files` | `shared`. |
| `identity` | `audit`, `configuration`, `customer`, `shared`, `staff`. |
| `integrations` | Brak implementacji zależnej od innych modułów. |
| `membership` | `configuration`, `customer`, `identity`, `offering`, `shared`. |
| `offering` | `configuration`, `shared`. |
| `payments` | `customer`, `identity`, `membership`, `offering`, `shared`. |
| `reporting` | `booking`, `communication`, `configuration`, `customer`, `documents`, `identity`, `membership`, `offering`, `scheduling`, `shared`, `staff`, `trainings`. |
| `scheduling` | `audit`, `configuration`, `customer`, `identity`, `offering`, `shared`, `staff`. |
| `shared` | Brak. |
| `staff` | `configuration`, `shared`. |
| `system` | Brak. |
| `trainings` | `audit`, `configuration`, `customer`, `offering`, `scheduling`, `shared`, `staff`. |

Współpraca urlopów pokazuje zastosowanie odwróconej zależności: kontrakt `TimeOffSubstitutions` jest w `staff`, a jego implementacja w `scheduling`. Dzięki temu proces nieobecności zleca operacje grafiku bez importowania przez `staff` jego implementacji.

## Rozdzielenie odpowiedzialności a stan dostępu do danych

Przyjętym kierunkiem jest jeden właściciel zapisu i współpraca przez jawne kontrakty. **Obecna aplikacja nie izoluje modułów osobnymi schematami ani użytkownikami bazy.** W kodzie istnieją bezpośrednie odczyty obejmujące tabele innych obszarów, m.in.:

- `offering.internal.MakeupPolicyLookup` odczytuje nazwę i aktywność `makeup_policy`; zapobiega to dodaniu odwrotnej zależności klas od `membership`.
- `booking.Participations` używa w wybranych zestawieniach połączenia z `schedule_event`.
- `scheduling.internal.TimeOffSubstitutionPlanning` łączy terminy z nieobecnościami kadry i wyborem zastępstw.
- odczyty zarządzania kontem w `identity` łączą konto z powiązanymi danymi profilu uczestnika/pracownika.

Są to opisane cechy aktualnej implementacji, a nie zalecenie obchodzenia kontraktów w nowym kodzie. Refaktoryzację należy planować z zachowaniem transakcji i kolejności blokad; samo przepisanie importów nie zapewnia izolacji danych.

## Co egzekwują testy architektury

`ModuleArchitectureTest` sprawdza wykrycie wszystkich 18 modułów, uruchamia `ApplicationModules.verify()` oraz osobno zakazuje zależności `staff` od `identity`. Obejmuje granice typów i cykle zależności. **Nie analizuje własności tabel ani tekstu zapytań SQL.** Zgodność persystencji wymaga także przeglądu kodu i testów integracyjnych procesów.

Przy zmianie granic należy sprawdzić kontrakty, zależności, dane i procesy opisane na tych stronach oraz zaktualizować odpowiednie źródła wiedzy. Reguły utrzymania: [Utrzymanie dokumentacji](Documentation-maintenance).

## Źródła

- [Pakiety backendu i deklaracje modułów](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend).
- [Test granic i zależności](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/ModuleArchitectureTest.java), [eksport shared.api](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/shared/api/package-info.java).
- [Mapowanie konta Firebase](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/AccountLookup.java).
- [Kontrakt urlopów i zastępstw](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/staff/TimeOffSubstitutions.java), [jego implementacja](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/TimeOffSubstitutionPlanning.java).
- [Przykład odczytu między obszarami](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/offering/internal/MakeupPolicyLookup.java).
- [Migracje](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration), w tym [utrwalanie rozliczeń V32](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V32__trainer_settlements.sql).
