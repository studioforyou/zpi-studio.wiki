# Powiadomienia

System zapisuje komunikaty dla konta i dostarcza je do skrzynki aplikacji, na telefon jako push albo oboma kanałami. Powiadomienie zawiera rolę odbiorcy i opcjonalnie profil uczestnika, którego dotyczy, dzięki czemu rodzic rozpoznaje komunikat dziecka, a trener odróżnia go od własnego komunikatu klienckiego.

## Odbiorcy i rodzaje

Odbiorców wyznacza backend na podstawie zdarzenia i aktywnych relacji. Komunikaty dziecka trafiają do jego uprawnionych aktywnych opiekunów. Konto z rolami klienta i trenera ma osobne preferencje dla obu ról.

| Obszar | Typy |
|---|---|
| Zajęcia i zapisy | `CLASS_REMINDER`, `CLASS_CHANGED`, `CLASS_CANCELLED`, `CLASS_AUTO_CANCELLED`, `CLASS_BOOKING_OPENED` |
| Lista rezerwowa | `WAITLIST_PLACE_OFFERED`, `WAITLIST_PLACE_GRANTED` |
| Karnety | `PASS_EXPIRING`, `PASS_LAST_ENTRY_USED` |
| Rozmowy i komunikaty | `NEW_MESSAGE`, `ANNOUNCEMENT` |
| Nieobecności | `TIME_OFF_APPROVED`, `TIME_OFF_REJECTED`, `TIME_OFF_CANCELLED` |
| Zastępstwa | `SUBSTITUTION_AVAILABLE`, `SUBSTITUTION_COVERED`, `SUBSTITUTION_ASSIGNED`, `SUBSTITUTION_CLAIM_REJECTED`, `SUBSTITUTION_CLOSED` |

Administrator w panelu włącza typy, edytuje polskie szablony i ustala wyprzedzenia przypomnień. Szablony obsługują określone placeholdery, np. dane terminu lub karnetu. Treść `ANNOUNCEMENT` pochodzi z konkretnego ogłoszenia.

Wysyłka zaproszenia e-mailem jest osobnym procesem. Kanały preferencji powiadomień to `PUSH` i `IN_APP`.

## Preferencje użytkownika

W ustawieniach profilu użytkownik decyduje osobno o push i skrzynce dla każdego typu w danej roli. Brak zapisanego nadpisania oznacza włączenie obu kanałów.

| PUSH | IN_APP | Rezultat |
|---|---|---|
| Włączony | Włączony | Rekord w skrzynce i próba wysłania na aktywne urządzenia |
| Wyłączony | Włączony | Rekord w skrzynce |
| Włączony | Wyłączony | Rekord do wysyłki i historii administratora, pominięty w skrzynce użytkownika |
| Wyłączony | Wyłączony | Nowy komunikat danego typu i roli jest pomijany |

Preferencje dotyczą kombinacji **konto + rola + typ**. Wybór profilu dziecka nie tworzy osobnych preferencji tego samego konta.

API `GET/PUT /api/v1/me/notification-preferences?role=CLIENT|TRAINER` pobiera i zapisuje ustawienia. Globalne wyłączenie typu przez studio blokuje nowe komunikaty. Zmiana preferencji pozostawia już zapisaną historię, a dispatcher ponownie sprawdza zgodę na push przed wysyłką.

Zgody marketingowe są obsługiwane przez moduł dokumentów. Najpierw ustala się uprawnionych odbiorców ogłoszenia marketingowego, następnie stosuje preferencje kanałów.

## Od zdarzenia do wiadomości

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
    N->>P: Wysyłka do aktywnych urządzeń
    P->>M: PUSH, jeśli włączony
    P->>D: Historia próby
    Note over D,L: Ponowienie niezakończonej publikacji
```

Operacja biznesowa publikuje zdarzenie wraz ze swoją transakcją. Listener po commit wyznacza odbiorców i tworzy komunikat przez `Notifications`. Rejestr publikacji Spring Modulith umożliwia ponowienie niezakończonej obsługi.

`dedup_key` identyfikuje komunikat i ogranicza duplikaty przy ponowieniu. W rozmowie kolejne nieprzeczytane wiadomości aktualizują jedną pozycję. Aktualizacja z nowszym, zmienionym payloadem ustawia ją ponownie jako nieprzeczytaną i odświeża `created_at`. Odczytanie rozmowy oznacza również jej powiadomienia jako przeczytane.

Zaproszenie jest wysyłane synchronicznie przez `InvitationMailer` w transakcji zaproszenia. Błąd wysyłki zwraca `EMAIL_NOT_SENT` i cofa zapis zaproszenia. Push jest obsługiwany po commit, więc błąd jego dostarczenia pozostawia zakończoną operację biznesową.

## Urządzenia i wynik wysyłki

Aplikacja rejestruje token przez `POST /api/v1/me/devices` i usuwa go przez `DELETE /api/v1/me/devices/{token}`. Aktywny token należy do jednego konta; rejestracja po zmianie zalogowanego użytkownika przenosi go na nowe konto.

Dispatcher wysyła na aktywne tokeny i zapisuje próby w `notification_delivery`:

| Status | Znaczenie |
|---|---|
| `SENT` | Dostawca przyjął wiadomość |
| `FAILED` | Błąd wysyłki |
| `TOKEN_INVALID` | Nieprawidłowy token; urządzenie zostaje unieważnione |
| `NO_DEVICE` | Konto nie ma aktywnego urządzenia |
| `SKIPPED` | Pominięcie, np. wyłączony push lub nieaktualna oferta z kolejki |

`SENT` i `read_at` opisują różne etapy: przyjęcie przez dostawcę oraz odczyt w aplikacji. Powiadomienie może być w skrzynce mimo braku zgody systemowej telefonu na push.

Lokalny `PUSH_PROVIDER=LOG` zapisuje komunikat w logu i zwraca wynik `SENT`. Aby wysłać push, ustaw `FCM` i zapewnij poświadczenia Firebase Admin SDK oraz token urządzenia właściwego projektu. iOS wymaga konfiguracji Apple Developer i APNs w Firebase.

### Ponowienia

Job wybiera do 500 powiadomień spełniających jednocześnie warunki:

- `scheduled_for` już minął;
- `created_at` mieści się w ostatnich 12 godzinach i jest starsze niż 2 minuty;
- od bieżącego `created_at` nie zapisano `SENT`, `NO_DEVICE` ani `SKIPPED`;
- liczba wyników `FAILED` od bieżącego `created_at` jest mniejsza niż 3.

**Czas liczy się od utworzenia lub odświeżenia powiadomienia, a nie od ostatniej próby.** Dwie minuty dają czas na pierwszą wysyłkę; kolejne próby następują przy przebiegach joba. Odświeżenie komunikatu przez upsert rozpoczyna nowe okno, a wcześniejsze wyniki dostawy pozostają w historii.

Przy kilku urządzeniach jeden wynik `SENT` kończy dobór całego komunikatu do ponowień. Błędy pozostałych tokenów są zachowane w historii prób.

Przed wysłaniem komunikatu o kolejce dispatcher sprawdza ponownie ofertę, odbiorcę, stan rezerwacji, termin i status zajęć. Nieaktualna oferta kończy się `SKIPPED`.

## Zadania okresowe

`NotificationJobs.run()` wykonuje kolejno:

1. Automatyczne odwołanie zajęć z niewystarczającą liczbą zapisów.
2. Automatyczne zapisy stałych grup.
3. Przypomnienia o zajęciach.
4. Przypomnienia o wygasającym karnecie.
5. Informacje o otwarciu zapisów.
6. Ponowienia dostarczeń.
7. Ponowienie nieukończonych publikacji zdarzeń starszych niż 2 minuty.

W stage Cloud Scheduler wywołuje job co 5 minut z Google OIDC. Lokalnie włącza go `JOBS_LOCAL_SCHEDULER_ENABLED`; Compose ustawia tę opcję domyślnie. Pierwszy przebieg następuje po minucie, następne z `fixedDelay` 5 minut.

Błąd jednej części jest logowany jako `Notification job part failed`, a pozostałe części nadal mogą działać. Diagnostykę joba i osobnego timera kolejki opisuje [Utrzymanie](Operations).

## Skrzynka i historia

Skrzynka pokazuje należne powiadomienia z `in_app=true`, od najnowszego terminu `scheduled_for`. Obsługuje podgląd szczegółów, licznik nieprzeczytanych, oznaczenie pozycji i wszystkich pozycji jako przeczytane. Filtr roli obejmuje również starsze rekordy bez przypisanej roli.

Historia administratora zawiera utworzone komunikaty, wyniki dostarczeń i stan odczytu. Dzięki temu można odróżnić brak komunikatu od problemu z wysyłką na urządzenie.

Dane komunikatu pozwalają przejść do rozmowy, karnetu lub terminu. Po przejściu aplikacja sprawdza aktualny zasób i uprawnienia do profilu.

## Sprawdzenie działania

1. Na koncie z rolami klienta i trenera ustaw różne kanały dla obu ról.
2. Wywołaj zdarzenie i porównaj skrzynkę z tabelą preferencji powyżej.
3. Dla rodzica sprawdź kontekst dziecka oraz dostęp po otwarciu komunikatu.
4. Przy `LOG` sprawdź rekord i log wysyłki. Przy `FCM` sprawdź telefon z aktywnym tokenem: otwartą aplikację, tło i przejście po dotknięciu.
5. Wyłącz powiadomienia systemowe i sprawdź, że operacja biznesowa i skrzynka nadal działają.
6. Wyślij kilka wiadomości w jednej rozmowie: jedna pozycja powinna się odświeżyć, a po otwarciu rozmowy zostać odczytana.
7. Dla kolejki zmień stan oferty przed ponowieniem i sprawdź `SKIPPED` dla nieaktualnego komunikatu.

Testy: [Testy i jakość](Testing-and-quality). Przygotowanie środowiska: [Uruchomienie](Local-development).

## Źródła

- [Typy i szablony](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/notification).
- [Notifications](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/notification/Notifications.java), [dispatcher i retry](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/notification/NotificationDispatcher.java).
- [Preferencje - migracja V31](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration/V31__notification_preferences.sql).
- [Job i scheduler lokalny](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/jobs), [Scheduler w Terraform](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/scheduler.tf).
- [Synchroniczny mail zaproszenia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/invitation/InvitationMailer.java).
