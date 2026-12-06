# Powiadomienia i komunikacja

## Wspólny model

Powiadomienie jest komunikatem dla **konta**, dotyczącym określonej roli i ewentualnie uczestnika. Aplikacja może pokazać je w swojej skrzynce (`IN_APP`), wysłać jako push (`PUSH`) albo użyć obu kanałów. Stan obecny uwzględnia preferencje dodane w [#310](https://github.com/studioforyou/zpi-studio/pull/310); dawny opis „każde powiadomienie zawsze jest w skrzynce” jest nieaktualny.

E-mail służy m.in. zaproszeniom do konta. Nie jest alternatywnym kanałem wszystkich typów powiadomień. SMS nie jest wdrożonym kanałem.

## Kto i o czym jest informowany

- Dorosły otrzymuje komunikat na swoje konto; komunikaty dziecka trafiają do uprawnionych aktywnych opiekunów.
- Kontekst uczestnika i roli pomaga rozróżnić np. `Klient · Zosia: …` od komunikatu trenerskiego.
- Jedna tożsamość z rolami klienta i trenera ma oddzielne preferencje dla tych ról.
- Odbiorcy wynikają z aktualnych relacji i danego zdarzenia, a nie z dowolnej listy wysłanej przez telefon.
- Dla opóźnionych komunikatów o kolejce dispatcher ponownie sprawdza aktualność miejsca, odbiorcę, termin i stan zajęć.

| Rodzina | Zaimplementowane typy |
| --- | --- |
| Zajęcia i zapisy | `CLASS_REMINDER`, `CLASS_CHANGED`, `CLASS_CANCELLED`, `CLASS_AUTO_CANCELLED`, `CLASS_BOOKING_OPENED` |
| Lista rezerwowa | `WAITLIST_PLACE_OFFERED`, `WAITLIST_PLACE_GRANTED` |
| Karnety | `PASS_EXPIRING`, `PASS_LAST_ENTRY_USED` |
| Rozmowy i komunikaty | `NEW_MESSAGE`, `ANNOUNCEMENT` |
| Nieobecności | `TIME_OFF_APPROVED`, `TIME_OFF_REJECTED`, `TIME_OFF_CANCELLED` |
| Zastępstwa | `SUBSTITUTION_AVAILABLE`, `SUBSTITUTION_COVERED`, `SUBSTITUTION_ASSIGNED`, `SUBSTITUTION_CLAIM_REJECTED`, `SUBSTITUTION_CLOSED` |

Administrator konfiguruje aktywność typów, treść szablonów i wyprzedzenia przypomnień. `ANNOUNCEMENT` bierze treść z konkretnego ogłoszenia. Placeholdery szablonów mają polskie nazwy i są ograniczone do obsługiwanych wartości; nie wykonują kodu lub dowolnych zapytań.

## Preferencje użytkownika

W profilu aplikacji użytkownik decyduje osobno o ekranie telefonu i skrzynce. Domyślnie oba kanały są włączone, jeśli brak nadpisania preferencji.

| PUSH | IN_APP | Rezultat |
| --- | --- | --- |
| Tak | Tak | Rekord przeznaczony do skrzynki i próba wysłania na urządzenia. |
| Nie | Tak | Powiadomienie w aplikacji, bez push. |
| Tak | Nie | Rekord techniczny potrzebny dostawie i historii administratora; niewidoczny w skrzynce użytkownika. |
| Nie | Nie | Nowe powiadomienie danego typu/roli nie jest tworzone. |

Preferencje dotyczą pary **konto + rola + typ**. Nie są osobną konfiguracją dziecka i opiekuna dla tego samego konta. API `GET/PUT /api/v1/me/notification-preferences?role=CLIENT|TRAINER` pozwala pobrać lub zmienić obsługiwane typy.

Globalne wyłączenie typu przez studio również blokuje tworzenie nowych powiadomień. Ponowne włączenie nie odtwarza automatycznie wszystkich wcześniej pominiętych komunikatów. Zmiana preferencji nie usuwa już zapisanej historii, a push jest sprawdzany ponownie w momencie wysyłki.

Preferencje kanałów nie zastępują zgód marketingowych z modułu `documents`. Dla ogłoszenia marketingowego trzeba najpierw ustalić uprawnionych odbiorców, potem zastosować ich kanały.

## Od zdarzenia do urządzenia

```mermaid
sequenceDiagram
    participant B as Operacja biznesowa
    participant D as PostgreSQL
    participant L as Listener po commicie
    participant N as Notifications
    participant P as Dispatcher / FCM
    participant M as Telefon
    B->>D: Zapis domeny i publikacji zdarzenia
    D-->>B: Commit
    L->>N: Odbiorcy, typ, kontekst, dedup_key
    N->>D: Ustawienia i preferencje, zapis/upsert
    N->>P: Próba dostawy do aktywnych urządzeń
    P->>M: PUSH, jeśli włączony
    P->>D: Historia próby
    Note over D,L: Niezakończona publikacja może zostać ponowiona
```

`Notifications` jest wspólnym wejściem dla tworzenia powiadomień. Ustawienia typu, kontekst roli/uczestnika i szablon są rozstrzygane na serwerze. Unikalny `dedup_key` ogranicza ponowne utworzenie tego samego komunikatu. Nowe wiadomości mogą aktualizować istniejącą pozycję rozmowy zamiast tworzyć osobną pozycję na każdą wiadomość; zmiana payloadu może ją ponownie oznaczyć jako nieprzeczytaną.

Rejestr Modulith i deduplikacja pomagają dokończyć operację po awarii. Nie tworzą bezwarunkowej gwarancji exactly-once delivery: FCM, kilka urządzeń i przerwanie procesu pozostają osobnymi etapami.

**Wyjątek:** zaproszenie e-mail jest wysyłane synchronicznie przez `InvitationMailer` w transakcji zaproszenia. Błąd maila powoduje `EMAIL_NOT_SENT` i cofnięcie zapisu; nie ma identycznego przebiegu jak push po commicie.

## Dostawa i ponowienia

`device_token` wiąże aktywne urządzenia z kontem. Dispatcher próbuje wysyłać na aktywne tokeny, zapisując wyniki:

| Status | Co oznacza |
| --- | --- |
| `SENT` | Dostawca przyjął wiadomość; nie jest potwierdzeniem odczytania przez człowieka. |
| `FAILED` | Błąd wysyłki, potencjalnie do ponowienia. |
| `TOKEN_INVALID` | Token urządzenia jest nieprawidłowy; zostaje unieważniony. |
| `NO_DEVICE` | Brak aktywnego urządzenia. |
| `SKIPPED` | Pominięcie, np. wyłączony push lub nieaktualna oferta z kolejki. |

Aktualna polityka ponowień obejmuje rekordy utworzone w ciągu ostatnich **12 godzin**, starsze niż **2 minuty**, z limitem **3 błędnych prób**. Wiek jest liczony od `created_at` aktualnej wersji powiadomienia, a nie od ostatniej próby wysyłki; nie jest to dwuminutowy backoff między próbami. Zapytanie wybiera maksymalnie 500 pozycji. `SENT`, `NO_DEVICE` lub `SKIPPED` dla aktualnej wersji powiadomienia zatrzymuje dobór do ponowień. To nie jest gwarancja ponownego wysłania na każde urządzenie, które wcześniej zawiodło.

`PUSH_PROVIDER=LOG` służy do lokalnego sprawdzania generowania komunikatu. Nie dowodzi dostawy na telefon. `FCM` wymaga poprawnych credentials, konfiguracji Firebase, tokenu urządzenia i uprawnień systemowych. Dla iOS pozostaje otwarte zadanie konfiguracji Apple/APNs [#238](https://github.com/studioforyou/zpi-studio/issues/238).

## Praca zależna od czasu

`NotificationJobs.run()` wykonuje niezależne części w tej kolejności:

1. automatyczne odwołanie zbyt mało licznych zajęć;
2. automatyczne zapisy członków stałych grup;
3. przypomnienia o zajęciach;
4. przypomnienia o wygasającym karnecie;
5. informowanie o otwarciu zapisów;
6. ponowienia nieudanych dostaw;
7. ponowienie publikacji zdarzeń niezakończonych od co najmniej dwóch minut.

Awaria jednej części jest logowana, a pozostałe mogą się wykonać. Odpowiedź HTTP `200` joba nie znaczy, że każda jego część odniosła sukces. To **zadanie biznesowe**, nie nieszkodliwy test połączenia: ręczne uruchomienie może zmienić zapisy lub odwołać zajęcia.

Na stage wyzwala je Cloud Scheduler co 5 minut, z Google OIDC. Lokalny scheduler wymaga osobnego włączenia. Wygaszanie ofert kolejki ma także oddzielny mechanizm czasowy; jego zachowanie przy Cloud Run bez CPU pomiędzy żądaniami opisano w [Operations](Operations). System nie obiecuje dostarczenia przypomnienia co do sekundy.

## Skrzynka, historia administratora i przejścia

Skrzynka użytkownika pokazuje należne powiadomienia z `in_app=true`, najnowsze pierwsze. Umożliwia odczyt, licznik nieprzeczytanych i oznaczenie wszystkich jako przeczytane. Filtr roli może uwzględniać starsze rekordy bez przypisanej roli. Zmiana kanału nie czyści starej skrzynki.

Administrator ma historię wysyłek i wyników prób. Wpis techniczny lub `SENT` nie dowodzi, że odbiorca otworzył powiadomienie. Odczyt w skrzynce jest inną informacją niż przyjęcie przez FCM.

Payload pozwala aplikacji przejść do odpowiedniej rozmowy, karnetu lub terminu. Otwarcie nie zwalnia z ponownej autoryzacji i sprawdzenia aktualnego zasobu: zajęcia lub rezerwacja mogły zostać anulowane, a przypisanie trenera zakończone.

## Jak sprawdzać ten obszar

1. Sprawdź konto, rolę, ustawienie typu w studiu i preferencje obu kanałów.
2. Przy lokalnym LOG zweryfikuj utworzenie rekordu i widoczność w skrzynce zgodną z `in_app`.
3. Dla push użyj środowiska FCM i rzeczywistego aktywnego tokenu; osobno sprawdź stan foreground/background i otwarcie.
4. Odmów uprawnienia systemowego: zapis biznesowy i skrzynka nie powinny zależeć od zgody na push.
5. Sprawdź ponowienie zdarzenia i brak niezamierzonego dublowania; dla rozmów także aktualizację jednej pozycji.
6. Zmień opiekę/stan rezerwacji przed retry oferty z kolejki i sprawdź, że nieaktualne zaproszenie nie zostaje wysłane.

Przykłady danych i seedów znajdują się w [Local-development](Local-development); testy źródłowe w [Testing-and-quality](Testing-and-quality).

## Źródła

- [Typy i szablony](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/notification).
- [Notifications](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/notification/Notifications.java), [dispatcher i retry](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/notification/NotificationDispatcher.java).
- [Preferencje — migracja V31](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V31__notification_preferences.sql).
- [Job i scheduler lokalny](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/jobs), [Scheduler w Terraform](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/scheduler.tf).
- [Synchroniczny mail zaproszenia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/invitation/InvitationMailer.java).
