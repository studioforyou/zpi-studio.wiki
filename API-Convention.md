# Konwencje i kontrakt API

## Źródło kontraktu

API jest generowane z kontrolerów i DTO przez springdoc. Na uruchomionym backendzie dostępne są:

- `GET /v3/api-docs` — OpenAPI 3.1 w JSON;
- `GET /swagger-ui.html` — interaktywny opis;
- [katalog operacji](API-catalogue) — przegląd wersji dokumentowanej w tej Wiki.

Z aktualnego commita wygenerowano **232 ścieżki, 286 operacji HTTP i 347 schematów**. Katalog nie jest obietnicą, że każda adnotacja opisuje wszystkie możliwe odpowiedzi. Reguły dostępu i zachowanie w błędach trzeba czytać razem z [Security](Security), [kodami błędów](API-Error-codes) i testami.

Operacje biznesowe są pod `/api/v1`. Wyjątki techniczne to m.in. `/api/ping`, `/actuator/health` i `/internal/jobs/notifications/run`. Konfiguracja OpenAPI obejmuje ścieżki `/api/**`, zatem zadania wewnętrzne i health opisano osobno.

## Uwierzytelnienie — rzeczywisty przepływ

Aplikacje logują użytkownika przez **Firebase Authentication SDK**. Do API przesyłają Firebase **ID token**, nie własny access token wystawiany przez Spring Boot:

```http
GET /api/v1/me
Authorization: Bearer <FIREBASE_ID_TOKEN>
Accept: application/json
```

Backend sprawdza token, wiąże jego `sub` z `identity_link.external_uid` i pobiera status, role i uprawnienia z PostgreSQL. `GET /api/v1/me` zwraca kontekst konta, a nie tokeny. Firebase SDK zajmuje się odnawianiem swojego ID tokenu; obecne klienty traktują odpowiedź `401` API jako utratę sesji.

**Nie ma zaimplementowanych backendowych endpointów `/api/v1/auth/login`, `/auth/refresh`, `/auth/logout` ani `/auth/register`**, które opisywała poprzednia Wiki. Obecność tabeli `local_credential` w schemacie nie zmienia tego faktu.

| Klasa żądania | Dowód dostępu |
| --- | --- |
| Standardowe API | Ważny Firebase ID token, aktywne konto, wymagane role/uprawnienia i relacja do zasobu. |
| `GET /api/v1/me` | Ważny Firebase ID token; można odczytać również stan nieaktywnego konta. Brak konta aplikacyjnego daje `403 ACCOUNT_NOT_FOUND`. |
| `GET /api/v1/invitations/{token}` i `POST …/{token}/accept` | Sekretny token zaproszenia. Operacje publiczne względem Firebase; przyjęcie nie zwraca sesji. |
| Health, ping, Swagger/OpenAPI | Publiczne ścieżki wskazane w SecurityConfig. |
| `/internal/**` | Google OIDC konta Cloud Scheduler, osobny wystawca i audience. Firebase ID token nie wystarcza. |

Nieistniejąca ścieżka w chronionej części może bez uwierzytelnienia odpowiedzieć `401`, zanim MVC rozstrzygnie dopasowanie kontrolera. O dostępności operacji świadczy kontrakt i kod, nie sam wynik takiej próby.

## Format danych

| Element | Zasada |
| --- | --- |
| Ścieżki | Angielskie nazwy domenowe, zwykle liczba mnoga i kebab-case. |
| Pola JSON i parametry | `camelCase`. |
| Enumy | Angielskie wartości z DTO, np. `ACTIVE`, `PERSONAL_TRAINING`. |
| Identyfikatory | UUID jako tekst; nie należy traktować ID konta, profilu i kadry jako zamiennych. |
| Chwile czasu | ISO 8601 z przesunięciem/UTC, np. `2026-12-06T16:00:00Z`. Panel interpretuje je w strefie studia; wiele mobilnych DTO używa strefy urządzenia przez `.toLocal()`. |
| Daty raportowe | Daty `yyyy-MM-dd`, interpretowane według strefy studia i reguły danego raportu. |
| Czas lokalny | Dostępność i reguły cykli mogą używać lokalnej godziny i dnia tygodnia. |
| Kwoty | Całkowite jednostki podrzędne oraz waluta, np. 12000 odpowiada 120,00 PLN. Konkretne nazwy pól wynikają z DTO. |
| Wartości opcjonalne | W konfiguracji Jackson pola `null` są obecne; nie utożsamiać `null` z zerem, pustym tekstem albo pominięciem pola w aktualizacji. |

Rodzaje wydarzeń w tej wersji to `CLASS`, `WORKSHOP`, `PERSONAL_TRAINING`, `CONSULTATION` i `BLOCK`. Historyczny przykład `GROUP_CLASS` z poprzedniej Wiki nie jest wartością obecnego `EventKind`.

## Odpowiedzi i listy

Najprostsza lista używa obiektu `{"items": [...]}`. Rosnące listy stronicowane zwracają:

```json
{
  "items": [],
  "page": 0,
  "size": 20,
  "totalItems": 0,
  "totalPages": 0
}
```

Numer strony jest liczony od zera. Domyślne `20` i maksimum `100` występują w standardowej konfiguracji, lecz nie należy narzucać stronicowania każdej operacji: kalendarze stosują okno czasu, wiadomości i załączniki kursory, a wybrane słowniki zwracają listę bez stron. Obsługa `sort` również zależy od endpointu.

| Wynik | Typowy HTTP | Uwaga |
| --- | --- | --- |
| Odczyt lub wynik akcji | 200 | Kształt DTO zależy od operacji. |
| Utworzenie | 201 | `Location` jest zwracane tam, gdzie kontroler je definiuje; nie każda operacja tworząca je ma. |
| Usunięcie | 204 lub odpowiedź akcji | Anulowanie rezerwacji i cofnięcie wypłaty są operacjami biznesowymi, nie uniwersalnym DELETE. |
| Błąd | 4xx/5xx | `application/problem+json` z `code`. |

Przy filtrach wielowartościowych trzeba sprawdzić konkretny kontrakt: część raportów przyjmuje parametry powtórzone lub oddzielone przecinkami, a inne żądania używają tylko pojedynczej wartości. Okno grafiku dobiera terminy nakładające się z okresem; nie zakładać, że filtrowane są wyłącznie początki wydarzeń.

## Kontekst profilu i autoryzacja obiektu

Nowe API klienta używa przede wszystkim ścieżek `/api/v1/me/profiles/{profileId}/…`. Trener pracuje m.in. pod `/api/v1/me/trainees` i `/api/v1/me/schedule-events`. Administrator korzysta z zasobów zarządczych, np. `/api/v1/customers`, `/api/v1/accounts` i `/api/v1/schedule-events`.

Sam wybór profilu w UI lub znajomość UUID nie daje dostępu. Backend ustala konto wykonujące operację z uwierzytelnienia i sprawdza własność, opiekę albo przypisanie trenera. Nie wysyła się dodatkowego nagłówka „aktywny profil”, któremu serwer miałby ufać bez sprawdzenia.

## Walidacja, konflikty i ponowienia

Żądania walidowane są przez Jakarta Validation i reguły biznesowe. Pola `version`, podglądy konsekwencji oraz identyfikatory operacji pełnią różne role:

- **Wersja** chroni konkretny obiekt przed nadpisaniem zmiany innego użytkownika. Przy konflikcie należy pobrać świeże dane i ponownie przedstawić decyzję.
- **Podgląd konsekwencji** pozwala potwierdzić np. odwołanie ze stratą wejścia. Backend ponownie weryfikuje warunki przy zapisie; zmieniony skutek może wymagać nowego potwierdzenia.
- **Identyfikator operacji rozliczeniowej** pomaga bezpiecznie ponowić zapis wypłaty. Nie jest ogólnym mechanizmem dla całego API.

Po utracie połączenia przy POST nie należy zakładać ani sukcesu, ani porażki. Najpierw należy odświeżyć stan. Nie wszystkie akcje można bezpiecznie powtarzać identycznie — np. ponowne opłacenie już opłaconego zamówienia testowego zwraca konflikt reguły `ORDER_NOT_PAYABLE`.

## Błędy

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "The resource was modified by another request. Reload it and try again.",
  "instance": "/api/v1/schedule-events/<eventId>",
  "code": "VERSION_CONFLICT"
}
```

`instance` wskazuje żądaną ścieżkę. `code` jest stabilnym identyfikatorem dla klienta; tekst `detail` nie jest kluczem logiki biznesowej ani gotowym polskim komunikatem. `VALIDATION_FAILED` dodaje tablicę `errors` z polem i kodem walidacji. Błędy dziedziny mogą dodawać własne właściwości, np. listę wymagań do świadomego nadpisania przez administratora.

Szczegóły nieoczekiwanych błędów serwera są logowane, a odpowiedź 5xx ma ogólny opis. Pełny katalog zaimplementowanych nazw znajduje się na stronie [API-Error-codes](API-Error-codes); nie zawiera dawnych nazw wyłącznie planowanych.

## Pliki i wiadomości

Nie ma publicznego, ogólnego uploadu `POST /api/v1/files` opisywanego w starej Wiki. W obecnym zakresie pliki są częścią wiadomości. Wysyłka ma kontrakt JSON lub multipart określony w kontrolerze rozmów; pobranie odbywa się przez ścieżkę wiadomości i załącznika:

`/api/v1/me/conversations/{conversationId}/messages/{messageId}/attachments/{attachmentId}`.

Maksymalnie 5 plików w wiadomości, do 10 MiB na plik i 30 MiB dla żądania multipart. Odczyt wymaga dostępu do wiadomości. Reguły typów, miniatur i usuwania opisują [Security](Security) oraz [aplikacje](Mobile-application).

## Jak sprawdzić kontrakt lokalnie

Po [uruchomieniu backendu](Local-development):

```powershell
Invoke-RestMethod http://localhost:8080/actuator/health
Invoke-WebRequest http://localhost:8080/v3/api-docs -OutFile openapi.json
```

```bash
curl -fsS http://localhost:8080/v3/api-docs -o openapi.json
```

Plik jest wynikiem zbudowanej wersji — przed porównaniem sprawdź commit i profil środowiska. Do prób chronionych operacji dostarcz własny ID token z właściwego projektu Firebase; nie zapisuj go w Wiki ani repozytorium.

## Źródła

- [OpenAPI i Jackson w application.yml](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml).
- [SecurityConfig](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/security/SecurityConfig.java), [MeController](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/identity/web/MeController.java).
- [Wspólne DTO, walidacja i wyjątki](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/shared/api).
- [Web apiClient](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/shared/api/apiClient.ts), [Dio AuthInterceptor](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/core/network/auth_interceptor.dart).
- [Kontrolery i DTO wiadomości](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/messaging).
