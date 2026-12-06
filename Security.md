# Bezpieczeństwo i kontrola dostępu

Ta strona opisuje zastosowane mechanizmy i ich granice. Nie jest certyfikatem zgodności prawnej ani wynikiem niezależnego audytu bezpieczeństwa.

## Tożsamość a konto w studiu

Firebase Authentication obsługuje dane logowania i ID token. PostgreSQL przechowuje konto aplikacyjne, status, role, uprawnienia i relacje domenowe. Powiązanie odbywa się przez `identity_link` z dostawcą `FIREBASE` i zewnętrznym UID, a nie przez samo porównanie adresów e-mail.

To ważne przy seedzie i uruchomieniu od zera: wpis konta w PostgreSQL nie tworzy automatycznie użytkownika Firebase. Użytkownik Firebase bez powiązanego konta również nie otrzymuje dostępu do danych studia.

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

Stan i role nie są kopiowane na stałe z tokenu. Konwerter odczytuje je z bazy przy uwierzytelnianiu żądania. Konto `ACTIVE` dostaje `ACCOUNT_ACTIVE`, `ROLE_<code>` oraz kody efektywnych uprawnień. Pozostałe konta nie dostają tych authorities.

## Role, uprawnienia i relacje

| Warstwa | Co sprawdza |
| --- | --- |
| JWT | Czy żądanie pochodzi od tożsamości uwierzytelnionej w odpowiednim projekcie Firebase. |
| Status konta | Czy dana tożsamość ma obecnie aktywny dostęp do aplikacji. |
| Rola | Czy może wykonać operację dla klienta, trenera lub administratora. |
| Uprawnienie | Czy ma dodatkową kompetencję, np. zarządzanie całym grafikiem. |
| Relacja do zasobu | Czy ten profil jest własny, objęty aktywną opieką, przypisaniem trenera albo zakresem administracji. |

Uprawnienia nie są identyczne z rolami. Dla konta nieadministracyjnego efektywny zbiór to uprawnienia ról oraz nadania `GRANT`, pomniejszone o `REVOKE`. W obecnym `AccountLookup` rola `ADMIN` otrzymuje wszystkie uprawnienia słownika. Nadanie uprawnienia nie omija osobnego wymogu `hasRole('ADMIN')` na endpointach administracyjnych.

Słownik obejmuje m.in. `CUSTOMER_ACCOUNT_CREATE`, `SCHEDULE_MANAGE_ALL`, `SCHEDULE_EDIT_OWN`, `AVAILABILITY_EDIT_OWN`, `CUSTOMER_HEALTH_READ`, `PASS_ADJUST` i `ATTENDANCE_CORRECT`. Obecność nazwy w słowniku nie dowodzi osobnego działającego ekranu - np. `ACCOUNT_APPROVE` pozostaje częścią modelu, mimo że nie ma pełnego samodzielnego onboardingu z rejestracji klienta.

Zmiany ról i wyjątków należą do administratora. Backend chroni ostatniego aktywnego administratora przed odebraniem roli; administracyjne operacje mają też ograniczenia dotyczące własnego konta.

## Opiekun i podopieczny

Konto, profil uczestnika i profil kadry mają różne identyfikatory. Opiekun działa we własnej sesji w imieniu uprawnionego dziecka. Serwer ustala aktora z tokenu i sprawdza relację opieki - wybór awatara w aplikacji nie jest pełnomocnictwem sam w sobie.

Trener ma dostęp do przypisanych, aktywnych uczestników w zakresie konkretnej funkcji. Karta i notatki zdrowotne wymagają dodatkowych warunków. Brak dostępu do podopiecznego może być przedstawiony jako `404`, aby nie ujawniać istnienia niedostępnego rekordu.

## Dane zdrowotne i dokumenty

Dostęp do notatek zdrowotnych wymaga równocześnie:

1. aktywnej współpracy z uczestnikiem;
2. uprawnienia `CUSTOMER_HEALTH_READ`;
3. zgody na udostępnienie danych danemu trenerowi (`can_view_health` na jego przypisaniu).

Sama zgoda udzielona innemu trenerowi nie otwiera danych całej kadrze. Zdarzenia audytowe zmian notatek nie powinny kopiować surowej treści zdrowotnej. Notatki mogą być archiwizowane; nie należy opisywać tego jako fizycznego usunięcia wszystkich danych.

Dokumenty są wersjonowane. Akceptacja dotyczy konkretnej wersji, a opcjonalną zgodę można cofnąć zgodnie z kontraktem. Zgody marketingowe oraz ustawienia powiadomień to odrębne mechanizmy: wyłączenie push nie jest cofnięciem marketingowej zgody dokumentowej, a zgoda marketingowa nie daje dostępu do danych zdrowotnych.

## Zaproszenia i zarządzanie hasłem

Zaproszenie zawiera sekret pozwalający wyświetlić i przyjąć dane zaproszenie bez sesji Firebase. Ma termin ważności i stan wykorzystania. Nie należy przekazywać linku przypadkowym osobom ani umieszczać prawdziwego tokenu w zgłoszeniu błędu.

Przyjęcie tworzy tożsamość Firebase i aktywuje konto. Odpowiedź zwraca e-mail, po czym klient loguje się przez Firebase. Reset i zmiana hasła również należą do Firebase, a nie do fikcyjnego backendowego `/auth/password-reset`.

Administrator utworzony przez `POST /api/v1/admin-accounts` dostaje wygenerowane hasło zwracane tylko w odpowiedzi. Utworzenie nie przejmuje istniejącej tożsamości Firebase o tym samym e-mailu. Hasło przekazuje się odbiorcy poza publiczną dokumentacją.

E-mail zaproszenia jest wysyłany synchronicznie w transakcji: `EMAIL_NOT_SENT` cofa zapis zaproszenia. To wyjątek od asynchronicznych powiadomień biznesowych po commicie. Nie należy zakładać, że wycofanie transakcji PostgreSQL automatycznie wycofa każdą operację wykonaną wcześniej w zewnętrznym systemie Firebase/Brevo.

## Pliki i rozmowy

Backend autoryzuje dostęp do wiadomości przed zwróceniem załącznika. Prywatny bucket GCS nie jest publicznym repozytorium zdjęć; nie ma mechanizmu udostępniania załączników przez publiczny signed URL.

Pliki przechodzą kontrolę rozmiaru i rozpoznawanie zawartości. Dla obsługiwanych zdjęć usuwane są techniczne lokalizacje GPS z EXIF/XMP, a miniatury nie zawierają metadanych. To nie jest gwarancja anonimizacji dowolnego dokumentu: treść wpisana przez człowieka, twarz, adres widoczny na zdjęciu lub dane w PDF nadal mogą identyfikować osobę.

Dostęp do wiadomości uwzględnia m.in. usunięcie i okres uczestnictwa w rozmowie. Odpowiedź może być buforowana prywatnie; cofnięcie dostępu po stronie serwera nie usuwa automatycznie kopii wcześniej pobranej przez uprawnioną osobę. Usunięcie wiadomości uruchamia usuwanie plików po commicie; kopie zapasowe bazy nie stanowią kopii zawartości bucketu.

## Rozdzielenie użytkowników i zadań infrastruktury

`/internal/**` ma osobny łańcuch zabezpieczeń. Wymaga tokenu Google z wystawcą `https://accounts.google.com`, oczekiwanym audience oraz zweryfikowanym e-mailem konkretnego konta Scheduler. Token użytkownika Firebase nie jest zamiennikiem. Bez konfiguracji `JOBS_OIDC_AUDIENCE` i `JOBS_OIDC_SERVICE_ACCOUNT` żądania są odrzucane.

W chmurze konto backendu otrzymuje uprawnienia do potrzebnych sekretów, bazy i prywatnego bucketu. Szczegóły faktycznych ról IAM i prywatnego połączenia z Cloud SQL zawiera [Infrastructure](Infrastructure).

## Obsługa błędów i ograniczenia

- Błędy mają stabilne kody; nieoczekiwane odpowiedzi 5xx nie zwracają surowego wyjątku.
- CSRF jest wyłączone dla bezstanowego API z tokenem Bearer. Nie oznacza to zgody na przejście na sesję cookie bez ponownej analizy CSRF.
- OpenAPI i Swagger są obecnie dostępne publicznie, także dla stage. Ewentualna polityka ich ekspozycji produkcyjnej nie jest zaimplementowaną gwarancją.
- Nie ma w tej dokumentacji dowodu przeprowadzenia testu penetracyjnego, kompletnej retencji/usuwania wszystkich danych osobowych ani formalnej zgodności z RODO.
- Bezpieczeństwo klientów, Firebase Rules/ustawienia projektu, dostęp do sekretów i kopii zapasowych należy oceniać razem. Poprawny test kontrolera nie zastępuje przeglądu konfiguracji środowiska.

## Źródła

- [SecurityConfig](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/SecurityConfig.java), [InternalJobsSecurityConfig](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/InternalJobsSecurityConfig.java).
- [AccountLookup](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/AccountLookup.java), [FirebaseJwtAuthenticationConverter](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/FirebaseJwtAuthenticationConverter.java).
- [Zaproszenia](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/invitation), [administratorzy](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/admin).
- [TraineeCardService](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/trainings/internal/TraineeCardService.java).
- [Pliki](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/files), [rozmowy](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/messaging).
