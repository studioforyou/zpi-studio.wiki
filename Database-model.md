# Model bazy danych

> Schemat z migracji `main` [`22b98bc`](https://github.com/studioforyou/zpi-studio/commit/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026 r. Ostatnia migracja: `V32__trainer_settlements.sql`.

PostgreSQL przechowuje dane jednego studia. Baza jest wspólna dla wszystkich modułów backendu; nie ma osobnych baz poszczególnych klientów ani mechanizmu wielodostępności wielu studiów. Pliki binarne znajdują się poza PostgreSQL, lokalnie lub w prywatnym GCS; baza zawiera metadane i powiązania.

Migracje aplikacji tworzą **75 tabel**. W tej liczbie jest techniczny rejestr `event_publication`; dodatkowo Flyway utrzymuje swoją `flyway_schema_history`. V2 utworzyła 67 tabel, a kolejne migracje dodały osiem. Aktualnego schematu nie można odtworzyć przez wykonanie samej V2.

Diagramy relacji biznesowych są na stronie [Model domenowy](Domain-model-and-modules). Zasady tworzenia migracji, połączenia i seedowania opisuje [Obsługa bazy](Database-instructions).

## Konwencje i semantyka

| Obszar | Zasada |
| --- | --- |
| Nazwy | `snake_case`, nazwy biznesowe bez prefiksu modułu. Starsze `COMMENT ON TABLE` pomagają znaleźć pierwotny zamiar, lecz trzeba uwzględnić dalsze migracje i aktualny kod. |
| Identyfikatory | Zwykle UUID. Wyjątki obejmują słowniki ról/uprawnień/typów powiadomień, `audit_log` z identyfikatorem liczbowym i tabele relacji z kluczami złożonymi. |
| Czas zdarzeń | `TIMESTAMPTZ`; API posługuje się chwilami z offsetem/UTC. Daty ważności karnetów są typu `DATE`. Reguły cykliczne przechowują lokalne godziny i strefę studia. |
| Pieniądze | `NUMERIC(10,2)` oraz kod waluty `CHAR(3)`; logika Javy używa `BigDecimal`. Kwoty nie są przechowywane jako liczby zmiennoprzecinkowe. |
| Statusy | Tekstowe wartości `VARCHAR`, mapowane na enumy lub sprawdzane przez logikę. Nie każdy dopuszczalny status jest ograniczony bazowym `CHECK`. |
| Brak limitu | `customer_pass.entries_remaining = null` oznacza wejścia bez limitu; `0` oznacza brak dostępnych wejść. |
| Historia | Zwykle statusy, daty końca/archiwizacji i dopisywane dzienniki. Nie jest to bezwzględny zakaz `DELETE`: są też operacje zastępujące relacje, usuwanie plików i czyszczenie rejestrów technicznych. |
| Wersje | Wybrane zmiany wysyłają `version`/`expectedVersion`, a stare żądanie dostaje konflikt. Nie każda tabela ma taką kolumnę. |
| Dane zdrowotne | Oddzielne rekordy notatek oraz kontrola uprawnienia i zgody na przypisaniu klient-trener. Sam odczyt danych z bazy nie zastępuje autoryzacji aplikacji. |

## Pełny katalog tabel

Nazwy w pierwszej kolumnie odpowiadają rzeczywistym tabelom migracji. „Właściciel” oznacza obszar odpowiedzialności przyjęty na podstawie bieżącego kodu; wyjątki od izolacji odczytów opisano na stronie [Moduły backendu](Backend-modules#rozdzielenie-odpowiedzialności-a-stan-dostępu-do-danych).

### Tożsamość - `identity` (10)

| Tabela | Znaczenie i ważne powiązania |
| --- | --- |
| `account` | Konto dostępu, e-mail, status, daty aktywacji i utworzenia. Unikalność `lower(email)` ignoruje wielkość liter. |
| `identity_link` | Mapowanie `provider` + `external_uid` na konto. Firebase UID jest identyfikatorem zewnętrznym, nie UUID konta. |
| `local_credential` | Pozostałość wariantu własnego logowania; obecne uwierzytelnianie jej nie używa. |
| `account_invitation` | Zaproszenie do konta: hash sekretnego tokena, termin ważności, autor, użycie/unieważnienie. |
| `role` | Słownik ról biznesowych. |
| `permission` | Słownik szczegółowych uprawnień. |
| `role_permission` | Domyślne uprawnienia roli. |
| `account_role` | Przypisania ról do konta. Jedno konto może mieć kilka ról. |
| `account_permission_override` | Indywidualne nadanie lub odebranie uprawnienia kontu. |
| `account_status_change` | Historia statusów konta, z autorem i powodem. |

### Uczestnicy - `customer` (4) i kadra - `staff` (5)

| Tabela | Znaczenie i ważne powiązania |
| --- | --- |
| `customer_profile` | Profil dorosłego lub dziecka; opcjonalne unikalne `account_id`. Punkt odniesienia rezerwacji i uprawnień. |
| `guardianship` | Dorosły profil opiekuna i profil dziecka. Nie jest bezpośrednią relacją konto-konto. |
| `staff_assignment` | Bieżące i zakończone współprace uczestnika z pracownikiem, zakres oraz `can_view_health`. |
| `customer_interest` | Zainteresowania usługami, wykorzystywane m.in. przy informacji o zapisach. |
| `staff_profile` | Profil kadry powiązany z kontem, dane kontaktowe i status aktywności. |
| `staff_qualification` | Usługi, do których prowadzenia pracownik ma kwalifikacje. |
| `trainer_availability` | Przedziały dostępności kadry z datami obowiązywania i lokalnymi godzinami. |
| `staff_time_off` | Nieobecności/urlopy, przedział czasu, status decyzji, autorzy i wersja. |
| `staff_rate` | Zarezerwowany model stawek; nie służy obecnie do automatycznego naliczania rozliczeń. |

### Oferta - `offering` (4) i konfiguracja - `configuration` (2)

| Tabela | Znaczenie i ważne powiązania |
| --- | --- |
| `service_type` | Usługi, kategorie, domyślny czas, limity wieku/liczby uczestników i aktywność. |
| `pass_product` | Produkt karnetowy, grupa docelowa, rodzaj i opcjonalna polityka odrabiania. |
| `pass_product_variant` | Wariant liczby wejść, ważności i ceny. Historia wariantów zachowuje odniesienia kupionych karnetów. |
| `pass_product_service` | Usługi pokrywane przez produkt. |
| `studio` | Dane studia, strefa, waluta, horyzont automatycznych zapisów, okno niezgodności i wymóg akceptacji zastępstw. |
| `booking_policy` | Wersjonowane zasady studia/usługi/grupy/terminu. Wartość `null` pola oznacza dziedziczenie. |

### Grupy i podopieczni - `trainings` (5)

| Tabela | Znaczenie i ważne powiązania |
| --- | --- |
| `training_group` | Stała grupa usługi, aktywność i opcjonalny własny horyzont automatycznych zapisów. |
| `group_membership` | Historia członkostwa uczestnika: `joined_on`, wyłączny koniec `left_on`, `auto_book`, autor. |
| `trainee_card` | Cele i doświadczenie uczestnika, jedna karta współdzielona przez uprawnionych trenerów, z wersją. |
| `health_note` | Ograniczenia zdrowotne i przeciwwskazania; notatka jest archiwizowana z autorem, a nie edytowana. |
| `trainer_note` | Tabela przewidziana na osobne notatki trenerskie, bez odrębnej obsługi w obecnej aplikacji. |

### Grafik i zastępstwa - `scheduling` (9)

| Tabela | Znaczenie i ważne powiązania |
| --- | --- |
| `resource` | Sale/zasoby. V5 usunęła `capacity_units`; współdzielenie nie opiera się już na liczbie jednostek sali. |
| `service_type_resource` | Które sale może wykorzystać usługa i która jest domyślna. |
| `recurrence_series` | Reguła cykliczna, lokalny czas i daty, domyślne przydziały, powiązanie z usługą i ewentualnie grupą. |
| `schedule_event` | Konkretna instancja: czas, rodzaj, status, widoczność, pojemność uczestników, wyjątek serii, dane odwołania, wersja i `force_run`. |
| `event_staff` | Kadra konkretnego terminu i rola `LEAD`/`ASSIST`. |
| `event_resource` | Sale konkretnego terminu. `blocks_whole_room` wyklucza równoczesne użycie tej sali przez jakiekolwiek inne zajęcia. |
| `schedule_change_notice` | Zmiana czasu/sal/kadry dla jednego klienta lub pracownika; poprzednie i nowe wartości oraz zamknięcie komunikatu. |
| `substitution_request` | Zgłoszenie zastępstwa, oryginalny i zastępujący trener, kandydatura, decyzja i wersja. Jego obsługa jest w `scheduling`. |
| `time_off_substitution` | Wybrane/odznaczone terminy nieobecności; klucz `(time_off_id, event_id)`. |

### Rezerwacje - `booking` (3) i karnety - `membership` (5)

| Tabela | Znaczenie i ważne powiązania |
| --- | --- |
| `reservation` | Uczestnik i termin, źródło zapisu, finansowanie, zapisane warunki odwołania, faktyczny skutek anulowania, obecność, potwierdzenie trenera, stan rozliczenia i wersja. |
| `waitlist_entry` | Pozycja w kolejce lub oferta miejsca, wybrany karnet, termin oferty i wynik powiązany z rezerwacją. |
| `training_dispute` | Niezgodność dotycząca personalnego udziału, zgłaszający, uzasadnienie i decyzja administratora z rzeczywistym skutkiem. |
| `makeup_policy` | Zasady przyznawania i ważności odróbek oraz ewentualny limit na karnet. |
| `customer_pass` | Konkretny karnet uczestnika: wariant, opcjonalna pozycja zamówienia, zapisane dane zakupu, ważność, saldo i wersja. |
| `pass_suspension` | Przedział zawieszenia, powód, autor i ewentualne anulowanie. |
| `makeup_credit` | Jedna odróbka: źródłowy karnet, opcjonalna źródłowa rezerwacja, ważność i wykorzystanie. |
| `pass_ledger` | Dziennik salda/ważności. Powiązanie z rezerwacją i rodzajem chroni przed ponownym rozliczeniem; V29 dodała odnośnik do zawieszenia. |

### Dokumenty - `documents` (4)

| Tabela | Znaczenie i ważne powiązania |
| --- | --- |
| `document` | Definicja dokumentu/zgody i wymagania ogólne. |
| `document_version` | Konkretna wersja treści z datami i publikacją. Akceptacja dotyczy właśnie wersji. |
| `document_service_requirement` | Usługi wymagające danego dokumentu. |
| `document_acceptance` | Uczestnik akceptujący wersję, konto wykonujące operację (np. opiekun) oraz ewentualne wycofanie. |

### Komunikacja - `communication` (13)

| Tabela | Znaczenie i ważne powiązania |
| --- | --- |
| `conversation` | Rozmowa prywatna, grupowa albo dla konkretnego terminu, z zasadą odpowiedzi klientów. |
| `conversation_participant` | Dostęp i znacznik przeczytania, opuszczenie rozmowy i ukrycie jej na liście. |
| `message` | Wiadomość, autor, treść i usunięcie. Treść może być pusta przy samych plikach. |
| `message_attachment` | Plik wiadomości, kolejność i oznaczenie zdjęcia; odwołanie do `stored_file`. |
| `announcement` | Wysłany komunikat/oferta, grupa odbiorców i liczba pominiętych osób bez zgody. |
| `announcement_template` | Wielokrotnie używany wzór ogłoszenia. |
| `notification_type` | Słownik i konfiguracja aktywności danego rodzaju powiadomienia. |
| `notification_template` | Treść, tytuł, kanał, język i domyślna wersja wzorca. |
| `notification_preference` | Wybór odbiorcy osobno dla roli, typu i kanału `PUSH`/`IN_APP`; brak rekordu oznacza domyślne włączenie. |
| `notification` | Powiadomienie konta, jego rola i profil, stan odczytu, klucz deduplikacji oraz `in_app`. |
| `notification_delivery` | Oddzielna próba dostarczenia push i jej wynik; nie jest drugim powiadomieniem użytkownika. |
| `device_token` | Token FCM aktualnego konta na urządzeniu, rejestracja i unieważnienie. |
| `notification_lead_time` | Od jednego typu do wielu momentów przypomnienia przed zdarzeniem. |

### Zamówienia - `payments` (4), rozliczenia - `reporting` (3) i infrastruktura (4)

| Tabela | Właściciel | Znaczenie i ważne powiązania |
| --- | --- | --- |
| `customer_order` | `payments` | Kupujący, kwota/waluta i status zamówienia. |
| `order_item` | `payments` | Wariant karnetu, zapisane dane ceny/nazwy, uczestnik korzystający z zakupu. |
| `payment` | `payments` | Zapis płatności; bieżący zakup używa dostawcy `MOCK`. |
| `payment_webhook_event` | `payments` | Model deduplikacji przyszłych webhooków operatora, bez działającej obsługi na tej wersji. |
| `trainer_settlement` | `reporting` | Jedno rozliczenie pracownika za miesiąc; waluta i wersja operacji. |
| `trainer_settlement_revision` | `reporting` | Dopisana akceptacja/korekta: kwota, decyzja o niepotwierdzonych godzinach, pełny snapshot JSONB, odcisk źródła, powód i autor. |
| `trainer_payout` | `reporting` | Ewidencja wypłaty albo wpis odwracający wcześniejszą wypłatę; kwota, data, sposób i uzasadnienie. Nie inicjuje przelewu. |
| `stored_file` | `files` | Lokalizacja treści, nazwa, typ, rozmiar, suma kontrolna, wymiary i opcjonalna miniatura. |
| `audit_log` | `audit` | Autor, moduł, typ/ID obiektu, działanie, zmiany JSONB, powód i czas. |
| `calendar_feed` | `integrations` | Tabela dla prywatnego linku kalendarza; na opisanym `mainie` nie ma jeszcze obsługującej ją funkcji. |
| `event_publication` | Infrastruktura Modulith / `shared` | Rejestr trwałych publikacji do listenerów, próby i zakończenie dostarczenia. |

Starsze rezerwacje grupowe bez zapisanego kompletu warunków odwołania nie są automatycznie przeliczane według dzisiejszych zasad. Samodzielne odwołanie może wtedy zwrócić `CANCELLATION_TERMS_UNAVAILABLE`, mimo że zapis pozostaje widoczny w historii. Nie należy uzupełniać takich danych domniemanym skutkiem finansowym bez ustalenia historycznych warunków.

## Integralność i współbieżność

Kluczowe zabezpieczenia danych są połączeniem ograniczeń bazy i transakcji aplikacji:

| Przypadek | Zabezpieczenie |
| --- | --- |
| Dwie aktywne rezerwacje tej samej osoby na ten sam termin | Częściowy indeks unikalny `(event_id, customer_id) WHERE status = 'ACTIVE'`. |
| Dwie otwarte pozycje tej samej osoby w kolejce | Częściowy indeks dla `WAITING`/`OFFERED`; kolejność FIFO ustalona przez `(created_at, id)`. |
| Powtórne rozliczenie tego samego wejścia | Unikalność `(pass_id, reservation_id, kind)` dla niepustej rezerwacji, blokada karnetu i weryfikacja istniejących zapisów. |
| Dwa aktywne zgłoszenia zastępstwa terminu | Częściowa unikalność terminu przy statusie `OPEN`/`CLAIMED`. |
| Dwa aktualne członkostwa tej samej osoby w grupie | Częściowy indeks dla `left_on IS NULL`; logika dodatkowo interpretuje daty członkostwa. |
| Przesunięte wystąpienie serii generowane ponownie | Unikalność `(series_id, series_original_start)` dla terminu serii. |
| Nakładające się użycie prowadzącego lub całej sali | Blokady doradcze PostgreSQL pobrane przed kontrolą konfliktów. Sama baza nie ma ograniczenia wykluczającego wszystkie takie przedziały. |
| Nadpisanie nowszego stanu | Wersjonowane żądanie oraz blokady rekordów; przy konflikcie wymagane ponowne pobranie danych. |
| Dwa miesięczne rozliczenia pracownika | Unikalność `(staff_id, month)`, blokada nagłówka i porównanie jego wersji. |
| Podwójne odwrócenie wypłaty | Unikalne `reverses_id`, odwołanie do wypłaty tego samego rozliczenia oraz sprawdzenia usługi. |

W finansowaniu rezerwacji stosowana jest kolejność: termin → rezerwacje/kolejka → karnety, z porządkowaniem identyfikatorów karnetów przy operacji zbiorczej. Rezerwacja jest najpierw tworzona bez przypiętego finansowania, potem właściciel karnetu waliduje i blokuje uprawnienie, a dopiero następnie finansowanie jest przypinane. Ma to znaczenie dla kluczy obcych i uniknięcia zakleszczeń.

Dziennik karnetu, audyt oraz rewizje i wypłaty są dopisywane zgodnie z kontraktem aplikacji. Nie należy utożsamiać tego z uniwersalną blokadą `UPDATE`/`DELETE` dla uprzywilejowanego użytkownika bazy.

## Elementy schematu bez pełnej implementacji

- `local_credential` - aplikacja używa Firebase Authentication i nie ma lokalnego logowania hasłem Spring Security.
- `payment_webhook_event` - brak realnego operatora i webhooków potwierdzających płatności. Samo istnienie tabeli nie oznacza integracji Przelewy24.
- `staff_rate` - brak automatycznego liczenia wynagrodzenia ze stawek. Kwota miesięcznego rozliczenia jest zatwierdzana ręcznie.
- `trainer_note` - osobny model notatek jest w schemacie, lecz zaimplementowana karta korzysta z `trainee_card` i `health_note`.
- `calendar_feed` - funkcja synchronizacji kalendarza jest w otwartym PR #303, poza zakresem opisanego commita.
- `reservation.client_confirmed_at` - istnieje w modelu, lecz obecny personalny przepływ nie wymaga drugiego potwierdzenia przez klienta; obsługuje zgłoszenie niezgodności.

## Rozwój schematu po V2

| Migracje | Zmiana ważna przy odczytywaniu starego modelu |
| --- | --- |
| V3-V4, V8 | Słowniki ról i szczegółowych uprawnień, w tym administrator. |
| V5 | Usunięcie pojemności jednostkowej sali i zastąpienie `units_used` flagą `blocks_whole_room`. |
| V6-V7 | Flagi polityk i zapis warunków odwołania na rezerwacji. |
| V9 | Czasy przypomnień i rejestr publikacji Modulith; rola/profil odbiorcy powiadomienia. |
| V10-V12 | Wybrany karnet kolejki, ustawienia rozmów i zapis skutku personalnego odwołania. |
| V13-V19 | Typy/treści powiadomień; V15 dodatkowo tworzy `schedule_change_notice`, V16 wersjonuje kartę i autora archiwizacji notatki. |
| V20-V21 | Wersje decyzji zastępstw i nieobecności, powiązanie zastępstwa z urlopem i wybór terminów. |
| V23-V28 | Ogłoszenia, rezygnacja z odnowienia, kolejne typy powiadomień, skutek decyzji o sporze i szablony ogłoszeń. |
| V29 | Powiązanie zmian ważności z konkretnym zawieszeniem w historii karnetu. |
| V30 | Kolejność/rodzaj załącznika oraz wymiary i miniatury plików zdjęć. |
| V31 | Preferencje według roli i kanału, flaga widoczności `notification.in_app`. |
| V32 | Nagłówki rozliczeń miesięcznych, rewizje ze snapshotem i ewidencja wypłat. |

Numery mają lukę V22; sama luka nie jest błędem Flyway. Źródłem struktury jest uporządkowana sekwencja istniejących migracji, a źródłem przykładowych danych są osobne powtarzalne seedy. Nie należy utożsamiać uruchomienia seeda z migracją produkcyjnego schematu.

## Źródła

- [Pełny katalog migracji](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration), [V2](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V2__domain_model.sql).
- [Współdzielenie sal V5](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V5__room_sharing_per_event.sql), [blokady grafiku](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/scheduling/internal/ScheduleLocks.java).
- [Warunki odwołania V7](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V7__reservation_cancellation_snapshot.sql), [blokowanie i odświeżanie karnetu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/membership/internal/CustomerPassLock.java).
- [Preferencje powiadomień V31](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V31__notification_preferences.sql), [rozliczenia V32](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V32__trainer_settlements.sql).
- [Implementacja zapisu rozliczeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/reporting/internal/TrainerSettlementStore.java), [symulowana płatność](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/payments/internal/PassOrderService.java).
