# Kody błędów API

> Wszystkie **108** wartości rzeczywistego `ErrorCode` z commita [22b98bc](https://github.com/studioforyou/zpi-studio/commit/22b98bc47075851167b0ac62ed9c3327dd9ba4bf). To katalog implementacji, nie lista planowanych nazw.

Backend zwraca Problem Details z `code`. Klient dobiera zachowanie po kodzie, a nie po angielskim `detail`. Znaczenie zależy od wykonywanej operacji; opis w tabeli jest skrótem. Format odpowiedzi i dodatkowe pola: [API-Convention](API-Convention).

Po `401` obecne klienty kończą sesję; Firebase SDK obsługuje jej zwykłe odnawianie. Po konflikcie wersji lub zmienionym podglądzie trzeba odświeżyć dane i ponownie przedstawić decyzję. Odpowiedź 5xx nie zwraca surowego wyjątku.

## HTTP 400

| Kod | Znaczenie |
| --- | --- |
| `MALFORMED_REQUEST` | Nie można odczytać żądania lub parametru. |
| `VALIDATION_FAILED` | Błąd walidacji; szczegóły w errors. |

## HTTP 401

| Kod | Znaczenie |
| --- | --- |
| `UNAUTHENTICATED` | Brak ważnego tokenu uwierzytelnienia. |

## HTTP 403

| Kod | Znaczenie |
| --- | --- |
| `ACCESS_DENIED` | Brak uprawnienia lub dostępu do danych. |
| `ACCOUNT_NOT_FOUND` | Tożsamość Firebase nie ma powiązanego konta aplikacji. |
| `HEALTH_DATA_NOT_SHARED` | Brak wymaganego udostępnienia danych zdrowotnych. |

## HTTP 404

| Kod | Znaczenie |
| --- | --- |
| `NOT_FOUND` | Brak zasobu lub zasób niewidoczny dla wywołującego. |
| `INVITATION_NOT_FOUND` | Nieznany token zaproszenia. |

## HTTP 405

| Kod | Znaczenie |
| --- | --- |
| `METHOD_NOT_ALLOWED` | Nieobsługiwana metoda HTTP. |

## HTTP 409

| Kod | Znaczenie |
| --- | --- |
| `VERSION_CONFLICT` | Dane zmieniły się od odczytu; pobierz aktualną wersję. |
| `SETTLEMENT_EXISTS` | Rozliczenie tej osoby i miesiąca już istnieje. |
| `SETTLEMENT_SOURCE_CHANGED` | Podstawa godzin zmieniła się od zaakceptowanego podglądu. |
| `SETTLEMENT_OPERATION_CONFLICT` | Ponowienie operationId zawiera inną operację lub treść. |
| `SETTLEMENT_AMOUNT_CONFLICT` | Kwota jest sprzeczna z wypłatami lub dopuszczalnym saldem. |
| `PAYOUT_ALREADY_REVERSED` | Wybrana wypłata została już wycofana. |
| `ACCOUNT_ALREADY_EXISTS` | Adres jest zajęty przez konto aplikacji lub istniejącą tożsamość. |
| `ACCOUNT_STATUS_CONFLICT` | Status konta nie pozwala na tę zmianę. |
| `TRAINER_ALREADY_ASSIGNED` | Trener ma już aktywne przypisanie do uczestnika. |
| `DOCUMENT_ALREADY_ACCEPTED` | Ta wersja dokumentu ma już aktywną akceptację. |
| `AVAILABILITY_OVERLAP` | Nakładające się przedziały dostępności tego samego dnia. |
| `PASS_VARIANT_ALREADY_EXISTS` | Wariant produktu o tych parametrach już istnieje. |
| `MAKEUP_CREDIT_NOT_AVAILABLE` | Odróbka nie jest już dostępna w oczekiwanym stanie. |
| `CLASS_FULL` | Brak wolnego miejsca na zajęciach. |
| `CUSTOMER_SCHEDULE_CONFLICT` | Uczestnik ma nakładający się termin. |
| `CANCELLATION_CONSEQUENCE_CHANGED` | Skutek odwołania zmienił się od podglądu; potrzebne nowe potwierdzenie. |
| `DISPUTE_ALREADY_REPORTED` | Niezgodność została już zgłoszona. |
| `DISPUTE_ALREADY_RESOLVED` | Inny administrator rozstrzygnął sprawę. |
| `ALREADY_RESERVED` | Uczestnik ma już aktywny zapis. |
| `CLASS_NOT_FULL` | Są wolne miejsca; należy dokonać zwykłego zapisu. |
| `WAITLIST_OFFER_EXPIRED` | Upłynął termin potwierdzenia oferty. |
| `BOOKING_OVERRIDE_REQUIRED` | Administrator musi świadomie zaakceptować wskazane odstępstwa. |
| `RESOURCE_NAME_ALREADY_USED` | Nazwa sali lub zasobu jest już zajęta. |
| `RESOURCE_CAPACITY_EXCEEDED` | Termin koliduje z zajętością lub pojemnością sali. |
| `STAFF_SCHEDULE_CONFLICT` | Osoba prowadzi inny termin albo ma zatwierdzoną nieobecność. |
| `SUBSTITUTION_ALREADY_REQUESTED` | Istnieje już zgłoszenie zastępstwa. |
| `SUBSTITUTION_NOT_OPEN` | Zgłoszenie nie jest otwarte. |
| `SUBSTITUTION_NOT_ELIGIBLE` | Trener nie spełnia aktualnych warunków przejęcia. |
| `SUBSTITUTION_ALREADY_DECIDED` | Zgłoszenie lub kandydatura zostały rozstrzygnięte. |
| `ROLE_ALREADY_GRANTED` | Konto ma już daną rolę. |
| `PERMISSION_OVERRIDE_EXISTS` | Istnieje już nadpisanie tego uprawnienia. |
| `CONVERSATION_ALREADY_EXISTS` | Rozmowa tego rodzaju już istnieje. |
| `TIME_OFF_OVERLAP` | Nakładająca się zgłoszona lub zatwierdzona nieobecność. |
| `TIME_OFF_ALREADY_DECIDED` | Wniosek został już rozpatrzony lub anulowany. |
| `ANNOUNCEMENT_TEMPLATE_NAME_ALREADY_USED` | Nazwa szablonu ogłoszenia jest już zajęta. |
| `TRAINING_GROUP_NAME_ALREADY_USED` | Aktywna grupa o tej nazwie już istnieje. |
| `ALREADY_GROUP_MEMBER` | Uczestnik jest już członkiem grupy. |
| `SERIES_IN_OTHER_GROUP` | Seria jest już powiązana z inną grupą. |

## HTTP 410

| Kod | Znaczenie |
| --- | --- |
| `INVITATION_EXPIRED` | Upłynął termin zaproszenia. |
| `INVITATION_ALREADY_USED` | Zaproszenie zostało wykorzystane lub nie może być ponownie przyjęte. |

## HTTP 413

| Kod | Znaczenie |
| --- | --- |
| `FILE_TOO_LARGE` | Plik lub całe żądanie przekracza limit rozmiaru. |

## HTTP 415

| Kod | Znaczenie |
| --- | --- |
| `UNSUPPORTED_MEDIA_TYPE` | Nieobsługiwany Content-Type żądania. |

## HTTP 422

| Kod | Znaczenie |
| --- | --- |
| `OWN_ACCOUNT_CHANGE` | Administrator nie może zawiesić lub zamknąć własnego konta. |
| `CUSTOMER_NOT_ACTIVE` | Profil uczestnika jest nieaktywny. |
| `STAFF_NOT_TRAINER` | Osoba kadry nie ma wymaganej roli trenera. |
| `DOCUMENT_REVOCATION_NOT_ALLOWED` | Nie można cofnąć akceptacji wymaganego dokumentu w tym procesie. |
| `PASS_PRODUCT_ARCHIVED` | Produkt karnetu jest zarchiwizowany. |
| `PASS_VARIANT_INACTIVE` | Wariant karnetu jest nieaktywny. |
| `SERVICE_TYPE_UNAVAILABLE` | Rodzaj usługi jest niedostępny. |
| `PASS_AUDIENCE_MISMATCH` | Karnet jest przeznaczony dla innej kategorii uczestnika. |
| `PASS_NOT_USABLE` | Karnetu nie można użyć w tym terminie lub stanie. |
| `PASS_ENTRIES_EXHAUSTED` | Brak wejść do wykorzystania. |
| `MAKEUP_CREDIT_NOT_USABLE` | Odróbka nie spełnia warunków tego zapisu. |
| `MAKEUP_POLICY_UNAVAILABLE` | Polityka odrabiania nie istnieje lub jest nieaktywna. |
| `PASS_SERVICE_MISMATCH` | Karnet nie obejmuje danej usługi. |
| `PASS_SUSPENSION_NOT_ALLOWED` | Produkt lub limity nie pozwalają na zawieszenie. |
| `ORDER_NOT_PAYABLE` | Zamówienie nie oczekuje już na płatność. |
| `EVENT_NOT_BOOKABLE` | Na wydarzenie nie można się zapisać. |
| `BOOKING_NOT_OPEN` | Zapisy nie są jeszcze otwarte. |
| `BOOKING_CLOSED` | Zapisy zostały zamknięte. |
| `AGE_RESTRICTION` | Wiek uczestnika nie spełnia ograniczeń usługi. |
| `GROUP_MEMBERSHIP_REQUIRED` | Wymagane członkostwo w stałej grupie. |
| `REQUIRED_DOCUMENTS_MISSING` | Brak wymaganych akceptacji dokumentów. |
| `NO_ELIGIBLE_PASS` | Brak karnetu lub uprawnienia pozwalającego sfinansować zapis. |
| `CANCELLATION_NOT_ALLOWED` | Zasady nie pozwalają na odwołanie. |
| `FREE_CANCELLATION_EXPIRED` | Upłynął termin odwołania bez konsekwencji. |
| `EVENT_ALREADY_STARTED` | Wydarzenie już się rozpoczęło. |
| `RESERVATION_NOT_ACTIVE` | Rezerwacja nie jest aktywna. |
| `CANCELLATION_TERMS_UNAVAILABLE` | Brak zapisanych warunków pozwalających bezpiecznie rozliczyć odwołanie. |
| `DISPUTE_RESOLVED` | Spór ma rozstrzygnięcie wykluczające tę operację. |
| `DISPUTE_WINDOW_CLOSED` | Upłynął termin zgłoszenia niezgodności. |
| `PERSONAL_SESSION_NOT_HELD` | Trening nie spełnia warunku odbycia do tej operacji. |
| `PERSONAL_SESSION_NOT_CONFIRMED` | Trener nie potwierdził odbycia treningu. |
| `DISPUTE_RESOLUTION_UNAVAILABLE` | Wybrany sposób rozliczenia nie pasuje do finansowania treningu. |
| `ATTENDANCE_NOT_OPEN` | Nie rozpoczął się czas oznaczania obecności. |
| `ATTENDANCE_CLOSED` | Trener nie może już zmieniać obecności; potrzebna korekta administratora. |
| `EVENT_CANCELLED` | Odwołany termin nie ma obecności do oznaczenia. |
| `WAITLIST_DISABLED` | Lista rezerwowa jest wyłączona. |
| `WAITLIST_ENTRY_NOT_WAITING` | Wpis nie ma już stanu oczekiwania. |
| `WAITLIST_ENTRY_NOT_OFFERED` | Nie ma aktywnej oferty miejsca do potwierdzenia. |
| `RESOURCE_PARENT_INVALID` | Nieprawidłowa relacja zasobu nadrzędnego. |
| `RESOURCE_UNAVAILABLE` | Sala lub zasób jest niedostępny. |
| `STAFF_UNAVAILABLE` | Osoba kadry nie jest dostępna do tego przydziału. |
| `SERVICE_NOT_ALLOWED_IN_ROOM` | Rodzaj usługi nie jest dozwolony w sali. |
| `EVENT_NOT_EDITABLE` | Stan lub rodzaj terminu nie pozwala na zmianę. |
| `UNKNOWN_ROLE` | Nieznany kod roli. |
| `UNKNOWN_PERMISSION` | Nieznany kod uprawnienia. |
| `LAST_ACTIVE_ADMIN` | Operacja odebrałaby studiu ostatniego aktywnego administratora. |
| `CONVERSATION_READ_ONLY` | Rozmowa jest tylko do odczytu. |
| `CONVERSATION_STILL_ACTIVE` | Nie można wykonać operacji na nadal aktywnej rozmowie. |
| `RECIPIENT_WITHOUT_ACCOUNT` | Odbiorca nie ma konta pozwalającego odebrać wiadomość. |
| `FILE_TYPE_NOT_ALLOWED` | Zawartość pliku nie należy do dozwolonych typów. |
| `TIME_OFF_NOT_CANCELLABLE` | Nieobecności w tym stanie lub terminie nie można anulować. |
| `ANNOUNCEMENT_NO_RECIPIENTS` | Brak uprawnionych odbiorców komunikatu. |
| `TRAINING_GROUP_INACTIVE` | Przed zmianą członków lub zajęć trzeba reaktywować grupę. |
| `SERIES_SERVICE_MISMATCH` | Usługa serii nie pasuje do grupy. |
| `SERIES_ENDED` | Zakończonej serii nie można przyłączyć w tym procesie. |

## HTTP 500

| Kod | Znaczenie |
| --- | --- |
| `INTERNAL_ERROR` | Nieoczekiwany błąd; odpowiedź nie ujawnia szczegółów wewnętrznych. |

## HTTP 502

| Kod | Znaczenie |
| --- | --- |
| `EMAIL_NOT_SENT` | Nie udało się wysłać zaproszenia; zapis jest wycofywany. |

## Błędy pól

`VALIDATION_FAILED` dodaje tablicę `errors`. Pole `code` wewnątrz niej pochodzi z osobnego `FieldErrorCode`:

| Kod | Znaczenie |
| --- | --- |
| `REQUIRED` | Wymagana wartość nie została podana. |
| `INVALID_FORMAT` | Niepoprawny format, np. e-mail lub wzorzec. |
| `INVALID_VALUE` | Inne naruszenie walidacji wartości. |
| `TOO_SHORT` | Zbyt krótki tekst lub zbyt mało elementów. |
| `TOO_LONG` | Zbyt długi tekst lub zbyt wiele elementów. |
| `OUT_OF_RANGE` | Wartość poza dozwolonym zakresem. |

## Nazwy ze starszych założeń

Nazwy takie jak `INVALID_CREDENTIALS`, `REFRESH_TOKEN_INVALID`, `EVENT_FULL`, `PASS_NO_ENTRIES_LEFT` czy `DOCUMENT_ACCEPTANCE_REQUIRED` ze starej Wiki nie należą do obecnego enumu. Błędy logowania Firebase mają odrębne kody dostawcy. Nie należy dodawać do API obsługi wymyślonej nazwy tylko dlatego, że była w dawnym projekcie.

## Źródła

- [ErrorCode - nazwa i HTTP](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/shared/api/ErrorCode.java).
- [ApiExceptionHandler - mapowanie, walidacja i maskowanie 5xx](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/shared/api/ApiExceptionHandler.java).
- [FieldErrorCode](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/shared/api/FieldErrorCode.java).
