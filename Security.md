# Bezpieczeństwo i kontrola dostępu

Kontrola dostępu łączy uwierzytelnienie Firebase, bieżące uprawnienia konta i relację użytkownika z zasobem. Backend podejmuje decyzję przy każdym żądaniu; role widoczne w interfejsie służą wyborowi funkcji, a nie zastępują autoryzacji.

## Tożsamość a konto w studiu

Firebase Authentication obsługuje dane logowania i ID token. PostgreSQL przechowuje konto aplikacyjne, status, role, uprawnienia i relacje domenowe. `identity_link` wiąże zewnętrzny UID dostawcy `FIREBASE` z identyfikatorem konta. E-mail jest daną kontaktową i identyfikatorem logowania, ale samo dopasowanie adresu nie przyznaje dostępu do konta studia.

Uruchomienie konta testowego wymaga użytkownika w Firebase i odpowiadającego mu powiązania w PostgreSQL. Seed danych domenowych nie tworzy automatycznie tożsamości Firebase. Tożsamość bez lokalnego konta pozostaje bez dostępu do danych studia.

```mermaid
sequenceDiagram
    actor U as Użytkownik
    participant C as Flutter / React
    participant F as Firebase Auth
    participant B as Backend
    participant D as PostgreSQL
    U->>C: E-mail i hasło
    C->>F: Logowanie SDK
    F-->>C: ID token
    C->>B: Żądanie z Bearer ID token
    B->>B: Podpis, issuer, audience, czas ważności
    B->>D: UID → konto, status, role, uprawnienia
    D-->>B: Bieżące uprawnienia i relacje
    B->>B: Dostęp do konkretnego profilu / terminu
    B-->>C: DTO albo Problem Details
```

Token potwierdza tożsamość, a konwerter odczytuje bieżący status i role z bazy przy uwierzytelnianiu żądania. Konto `ACTIVE` otrzymuje `ACCOUNT_ACTIVE`, `ROLE_<code>` oraz kody efektywnych uprawnień. Konta o innych statusach pozostają bez tych authorities.

## Role, uprawnienia i relacje

| Warstwa | Co sprawdza |
| --- | --- |
| JWT | Czy żądanie pochodzi od tożsamości uwierzytelnionej w odpowiednim projekcie Firebase. |
| Status konta | Czy dana tożsamość ma obecnie aktywny dostęp do aplikacji. |
| Rola | Czy może wykonać operację dla klienta, trenera lub administratora. |
| Uprawnienie | Czy ma dodatkową kompetencję, np. zarządzanie całym grafikiem. |
| Relacja do zasobu | Czy ten profil jest własny, objęty aktywną opieką, przypisaniem trenera albo zakresem administracji. |

Rola grupuje kompetencje, a uprawnienie określa konkretną operację. Dla konta nieadministracyjnego efektywny zbiór obejmuje uprawnienia ról i nadania `GRANT`, pomniejszone o `REVOKE`. `AccountLookup` przyznaje roli `ADMIN` wszystkie uprawnienia słownika. Endpointy z warunkiem `hasRole('ADMIN')` wymagają także tej roli, niezależnie od indywidualnie nadanych uprawnień.

Słownik obejmuje m.in. `CUSTOMER_ACCOUNT_CREATE`, `SCHEDULE_MANAGE_ALL`, `SCHEDULE_EDIT_OWN`, `AVAILABILITY_EDIT_OWN`, `CUSTOMER_HEALTH_READ`, `PASS_ADJUST` i `ATTENDANCE_CORRECT`. Zawiera też `ACCOUNT_APPROVE`, przygotowane pod rozwój obsługi kont. Pełny proces samodzielnej rejestracji klienta nie jest udostępniony; konta uruchamia się przez zaproszenia i funkcje administracyjne.

Zmiany ról i wyjątków należą do administratora. Backend chroni ostatniego aktywnego administratora przed odebraniem roli; administracyjne operacje mają też ograniczenia dotyczące własnego konta.

## Opiekun i podopieczny

Konto, profil uczestnika i profil kadry mają różne identyfikatory. Opiekun działa we własnej sesji w imieniu dziecka objętego relacją opieki. Wybór awatara wskazuje profil operacji, a serwer ustala aktora z tokenu i sprawdza jego dostęp do wybranej osoby.

Trener ma dostęp do przypisanych, aktywnych uczestników w zakresie konkretnej funkcji. Karta i notatki zdrowotne wymagają dodatkowych warunków. Brak dostępu do podopiecznego może być przedstawiony jako `404`, aby nie ujawniać istnienia niedostępnego rekordu.

## Dane zdrowotne i dokumenty

Dostęp do notatek zdrowotnych wymaga równocześnie:

1. aktywnej współpracy z uczestnikiem;
2. uprawnienia `CUSTOMER_HEALTH_READ`;
3. zgody na udostępnienie danych danemu trenerowi (`can_view_health` na jego przypisaniu).

Udostępnienie jest zapisane na konkretnym przypisaniu klient-trener. Audyt dodania i archiwizacji notatki zapisuje autora, rodzaj operacji i identyfikator, bez kopiowania jej treści. Archiwizacja zachowuje notatkę jako historię, zamiast fizycznie usuwać dane. Obsługa nadawania i cofania `can_view_health` nie jest jeszcze dostępna jako kompletny przepływ ustawień klienta.

Dokumenty są wersjonowane. Akceptacja dotyczy konkretnej wersji, a opcjonalną zgodę można cofnąć zgodnie z kontraktem. Zgoda marketingowa określa dopuszczalność komunikacji marketingowej, preferencje powiadomień wybierają kanały i typy komunikatów, a `can_view_health` reguluje dostęp do danych zdrowotnych. Każdy z tych mechanizmów jest sprawdzany osobno.

## Zaproszenia i zarządzanie hasłem

Zaproszenie zawiera sekret umożliwiający wyświetlenie i przyjęcie zaproszenia bez sesji Firebase. Baza przechowuje jego hash, termin ważności i stan wykorzystania. Link jest poświadczeniem dostępu do tej operacji: przekazuje się go wyłącznie odbiorcy i usuwa z publicznych zgłoszeń oraz zrzutów ekranu.

Przyjęcie tworzy tożsamość Firebase i aktywuje konto. Odpowiedź zwraca e-mail, po czym klient loguje się przez Firebase. Reset i zmiana hasła korzystają z mechanizmów Firebase Authentication.

Administrator utworzony przez `POST /api/v1/admin-accounts` dostaje wygenerowane hasło zwracane tylko w odpowiedzi. Utworzenie nie przejmuje istniejącej tożsamości Firebase o tym samym e-mailu. Hasło przekazuje się odbiorcy poza publiczną dokumentacją.

E-mail zaproszenia jest wysyłany synchronicznie w transakcji: `EMAIL_NOT_SENT` cofa zapis zaproszenia. Pozostałe powiadomienia biznesowe zwykle korzystają z obsługi po zatwierdzeniu. Firebase i Brevo są systemami zewnętrznymi; rollback PostgreSQL obejmuje lokalne dane, a wykonane wywołania zewnętrzne wymagają osobnego sprawdzenia przy obsłudze błędu.

## Pliki i rozmowy

Backend autoryzuje dostęp do wiadomości przed zwróceniem załącznika i sam odczytuje jego treść z prywatnego GCS lub lokalnego storage. Załączniki są pobierane przez chroniony endpoint, bez publicznych signed URL.

Pliki przechodzą kontrolę rozmiaru i rozpoznawanie zawartości. Dla obsługiwanych zdjęć usuwane są techniczne lokalizacje GPS z EXIF/XMP, a miniatury nie zawierają metadanych. Ta obróbka dotyczy metadanych: twarze, adresy i treść zdjęć lub dokumentów pozostają widoczne i mogą identyfikować osobę.

Dostęp do wiadomości uwzględnia m.in. usunięcie i okres uczestnictwa w rozmowie. Odpowiedź może być buforowana prywatnie; cofnięcie dostępu po stronie serwera nie usuwa automatycznie kopii wcześniej pobranej przez uprawnioną osobę. Usunięcie wiadomości uruchamia usuwanie plików po commicie; kopie zapasowe bazy nie stanowią kopii zawartości bucketu.

## Rozdzielenie użytkowników i zadań infrastruktury

`/internal/**` ma osobny łańcuch zabezpieczeń. Wymaga tokenu Google z wystawcą `https://accounts.google.com`, oczekiwanym audience oraz zweryfikowanym e-mailem konkretnego konta Scheduler. Uwierzytelnienie zadań jest oddzielone od tokenów użytkowników Firebase. Bez konfiguracji `JOBS_OIDC_AUDIENCE` i `JOBS_OIDC_SERVICE_ACCOUNT` żądania są odrzucane.

W chmurze konto backendu otrzymuje uprawnienia do potrzebnych sekretów, bazy i prywatnego bucketu. Role IAM i połączenie z Cloud SQL opisuje [Infrastruktura](Infrastructure).

## Obsługa błędów i ograniczenia

- Błędy mają stabilne kody; nieoczekiwane odpowiedzi 5xx nie zwracają surowego wyjątku.
- CSRF jest wyłączone dla bezstanowego API z tokenem Bearer. Wprowadzenie uwierzytelniania opartego na cookie wymaga ponownego określenia ochrony CSRF.
- OpenAPI i Swagger są dostępne publicznie, także w konfiguracji stage. Zamknięcie ich dostępu wymaga zmiany reguł bezpieczeństwa i konfiguracji środowiska.
- Archiwizacja rekordów biznesowych zachowuje historię. Aplikacja nie ma kompletnego automatycznego procesu retencji i usuwania danych osobowych ze wszystkich powiązanych zasobów oraz kopii zapasowych.
- Przegląd bezpieczeństwa obejmuje wspólnie klientów, ustawienia projektu Firebase, IAM, sekrety, prywatny storage i kopie zapasowe. Testy autoryzacji aplikacji są jedną z części tej kontroli.

## Źródła

- [SecurityConfig](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/SecurityConfig.java), [InternalJobsSecurityConfig](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/InternalJobsSecurityConfig.java).
- [AccountLookup](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/AccountLookup.java), [FirebaseJwtAuthenticationConverter](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/FirebaseJwtAuthenticationConverter.java).
- [Zaproszenia](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/invitation), [administratorzy](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/admin).
- [TraineeCardService](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/trainings/internal/TraineeCardService.java).
- [Pliki](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/files), [rozmowy](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/messaging).
