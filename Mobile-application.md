# Aplikacja mobilna

Aplikacja Flutter jest klientem wspólnego API dla uczestników i trenerów. Administrator pracuje w [panelu webowym](Admin-application). Rodzic nie jest osobną rolą systemową: korzysta z roli `CLIENT`, a backend pozwala mu działać w imieniu wskazanych profili dzieci.

Opis dotyczy `main` z 6 grudnia 2026 r., commit [`22b98bc`](https://github.com/studioforyou/zpi-studio/commit/22b98bc47075851167b0ac62ed9c3327dd9ba4bf). W szczególności uwzględnia scaloną przebudowę aplikacji klienta (#281 / PR #311). Synchronizacja z zewnętrznym kalendarzem z otwartego PR #303 nie należy do tej wersji.

## Nawigacja i odpowiedzialność ekranów

### Klient

| Miejsce | Adres wewnętrzny | Co użytkownik robi |
| --- | --- | --- |
| Karnety | `/client/passes` | Przegląda własne karnety, wybiera osobę z rodziny, sprawdza wejścia i odróbki, przechodzi do zakupu lub przedłużenia. Widok rozdziela „Moje karnety” i „Kup karnet”. |
| Zajęcia | `/client/schedule` | W jednym kalendarzu przełącza „Moje” i „Wszystkie”. „Moje” obejmuje rezerwacje i treningi personalne; „Wszystkie” ofertę zajęć grupowych. |
| Historia treningów | `/client/schedule/history` | Przegląda miesiącami frekwencję i rozliczone wejścia; wybiera osobę albo całą rodzinę. |
| Szczegóły zajęć | `/client/schedule/classes/:eventId` | Otwiera arkusz nad kalendarzem, sprawdza zapis, dostępne karnety, kolejkę i możliwość odwołania. |
| Wiadomości | `/client/messages` | Prowadzi dostępne rozmowy, otwiera konwersacje i ich załączniki. |
| Profil | `/client/profile` | Edytuje dane uczestnika, przełącza rolę/profil, otwiera dokumenty oraz preferencje powiadomień. |
| Dokumenty i zgody | `/client/profile/documents` | Czyta wersje dokumentów i akceptuje wymagane dokumenty dla wybranego uczestnika. |
| Powiadomienia | `/client/notifications` | Otwiera skrzynkę z dzwonka dostępnego w nagłówkach zakładek. |
| Preferencje powiadomień | `/client/profile/notifications` | Wybiera kanały powiadomień w roli klienta. |

Dolna nawigacja ma cztery zakładki: **Karnety, Zajęcia, Wiadomości, Profil**. Zajęcia są domyślnym miejscem wejścia. Powrót do zakładki klienta otwiera jej początek; `ClientShell` nie zachowuje dowolnego, wcześniej otwartego podwidoku jako punktu wejścia.

Miesięczna historia wejść nie ma przełącznika przyszłych rezerwacji: wysyła `includeUpcoming=false`. Arkusz wejść konkretnego karnetu wysyła `includeUpcoming=true` i pokazuje także zaplanowane wykorzystanie tego karnetu. Wybór osoby i miesiąca w historii nie jest ogólną wyszukiwarką z filtrem produktu.

Kalendarz klienta nie jest już dawną parą osobnych zakładek „Oferta” i „Mój grafik”. Ma listę dni, pasek tygodnia, rozwijany miesiąc, filtry oraz przełącznik własnych zapisów i oferty. Lista początkowo obejmuje dwa tygodnie i może zostać rozszerzona. Szczegóły zajęć, wybór osoby i potwierdzenia korzystają ze wspólnych arkuszy klienta.

### Trener

| Miejsce | Adres wewnętrzny | Zakres |
| --- | --- | --- |
| Grafik | `/trainer/schedule` | Jeden kalendarz dni/tygodni/miesięcy z zajęciami grupowymi, personalnymi i konsultacjami przypisanymi trenerowi. |
| Dodawanie terminów | `/trainer/schedule/new-class`, `/trainer/schedule/new-personal-training`, `/trainer/schedule/new-consultation` | Formularze planowania właściwego rodzaju wydarzenia. Dostępność i konflikty rozstrzyga serwer. |
| Treningi | `/trainer/trainings` | Zakładki Podopieczni, Grupy i Zastępstwa. **Grupy w aplikacji trenera są nadal widokiem „wkrótce”**, mimo działających grup stałych w panelu administratora. |
| Karta podopiecznego | `/trainer/trainings/trainees/:customerId` | Pakiet, historia spotkań, wspólna karta treningowa i profil uczestnika. |
| Oferty zastępstw | `/trainer/trainings/substitutions` | Dostępne oferty i własne zgłoszenia; można zgłosić gotowość przejęcia zajęć lub wycofać zgłoszenie. |
| Wiadomości | `/trainer/messages` | Rozmowy z uprawnionymi podopiecznymi i rozmowy grupowe. Dzwonek otwiera `/trainer/messages/notifications`. |
| Profil i dostępność | `/trainer/profile`, `/trainer/profile/availability` | Dane trenera, dostępność, zgłaszanie nieobecności i ich stan. Lista nieobecności ma adres `/trainer/profile/availability/time-off`. |
| Preferencje powiadomień | `/trainer/profile/notifications` | Ustawienia kanałów dla roli trenera. |

Podsumowanie podopiecznego pokazuje stan pakietu i najbliższy termin. Szczegóły są podzielone na **Pakiet, Historia, Karta, Profil**. Historia jednej osoby nie zastępuje głównego grafiku obejmującego wszystkich podopiecznych.

## Sesja, role i profile rodzinne

1. Firebase Authentication potwierdza e-mail i hasło.
2. Aplikacja pobiera `GET /api/v1/me`; role, status konta, uprawnienia i dostępne profile pochodzą z backendu.
3. Dostęp do aplikacji otrzymuje aktywne konto mające co najmniej jedną obsługiwaną rolę (`CLIENT`, `TRAINER`). Sam poprawny login Firebase nie wystarcza.
4. Konto z kilkoma rolami/profilami wybiera kontekst pracy. Wybór jest zapamiętywany na urządzeniu osobno dla konta i ponownie sprawdzany podczas odtwarzania sesji.
5. Router przekierowuje niezalogowane osoby na logowanie, a zalogowane na przestrzeń bieżącej roli. Link zaproszenia może zostać zachowany podczas odtwarzania sesji.

Operacja dotycząca dziecka nadal jest wykonywana przez konto rodzica. Identyfikator profilu w adresie nie jest uprawnieniem: backend sprawdza relację opiekuna przy każdej operacji. Po zmianie konta lub profilu klient nie powinien używać danych ani formularza poprzedniego kontekstu.

W nowym kalendarzu rodzinny filtr osób **nie zmienia aktywnego profilu sesji**. Arkusz konkretnego wydarzenia otrzymuje własny zakres uczestnika. Również wybór osoby w Karnetach dotyczy tego widoku i zakupu dla tej osoby. Lokalna preferencja pokazywania powiązanych profili wpływa m.in. na rodzinny grafik; nie modyfikuje opieki, ról ani uprawnień na serwerze.

## Organizacja kodu

| Katalog | Odpowiedzialność |
| --- | --- |
| `lib/app` | Bootstrap Firebase, konfiguracja środowiska, router, powłoki ról, motywy i obsługa przejść z push. |
| `lib/core/auth` | Sesja, odtwarzanie/logowanie/wylogowanie, mapowanie `/me`, zapis wyboru roli/profilu. |
| `lib/core/network` | Dio, token w nagłówku, wspólne błędy transportu/API. |
| `lib/core/push` | Dostęp do FCM, zgoda systemowa i rejestracja urządzenia. |
| `lib/features/<obszar>/data` | Modele odpowiedzi, endpointy, repozytoria i providery danych obszaru. |
| `lib/features/<obszar>/presentation` | Ekrany, arkusze i elementy UI obszaru. |
| `lib/shared/widgets/client`, `lib/app/theme/client` | Wspólne komponenty i centralne tokeny przebudowanego interfejsu klienta. |
| `lib/l10n/app_pl.arb` | Teksty interfejsu; wygenerowany `lib/l10n/generated` nie jest ręcznie edytowany ani wersjonowany. |

Stan i zależności wiąże **Riverpod**; nawigację obsługuje **GoRouter**. `app_router.dart` reaguje na zmiany autoryzacji bez budowania nowego routera. Klient korzysta z własnej powłoki i tokenów wyglądu; trener z osobnej powłoki. Wspólna funkcjonalność danych nie oznacza identycznej kompozycji ekranów obu ról.

## Dostęp do API, odświeżanie i błędy

Dio używa adresu z `AppConfig`, ma 10-sekundowy limit połączenia i odbioru. Interceptor dołącza aktualny Firebase ID token jako `Authorization: Bearer ...`; odświeżanie tokenu należy do SDK Firebase. Odpowiedź `401` kończy sesję aplikacji. Błędy biznesowe są mapowane na komunikaty danego przepływu; patrz [API i błędy](API-Convention).

Providery danych mają zakresy uwzględniające konto, rolę lub uczestnika zależnie od funkcji. Mutacje unieważniają powiązane dane: np. zapis odświeża dostępność miejsca, rezerwacje oraz saldo karnetu. Widoki obsługują stany ładowania, błędu i pustych danych oraz odświeżanie. Powrót aplikacji na pierwszy plan odświeża m.in. kartę podopiecznego i dane wrażliwe na upływ czasu.

Konwersacja odpytywana jest co 5 sekund podczas otwartego widoku, a licznik nieprzeczytanych wiadomości co 30 sekund. Nie jest to komunikacja WebSocket ani gwarancja natychmiastowego dostarczenia. Push może dodatkowo odświeżyć skrzynkę i otworzyć odpowiednie miejsce w aplikacji.

Brak połączenia nie daje możliwości wykonania operacji biznesowej offline. Lokalny cache i zapamiętana sesja nie są kopią całej bazy ani kolejką poleceń, które zostaną automatycznie zapisane później.

## Szczególnie ważne zasady interfejsu

- **Odwołanie** pokazuje konsekwencję zwróconą przez serwer. Przy zmianie reguły lub wersji terminu użytkownik musi zobaczyć aktualny wynik i potwierdzić go ponownie.
- **Karta treningowa** jest wspólna dla trenerów uczestnika. Konflikt wersji wymaga pokazania nowszych danych zamiast cichego nadpisania; zmienione pola użytkownika są zachowywane w edycji.
- **Zdrowie** jest osobnym zakresem dostępu. Sekcja wymaga właściwego uprawnienia trenera i zgody na jego przypisaniu do podopiecznego.
- **Załączniki** mają własny postęp wysyłania, ograniczenia typu/rozmiaru, autoryzowane pobieranie i ograniczony cache. Szczegóły: [Powiadomienia i komunikacja](Notifications).
- **Powiadomienia** mają osobne ustawienia kanału push i skrzynki aplikacji, w zakresie konta i roli. Wyłączenie push albo odmowa zgody systemowej nie jest zmianą reguł rezerwacji.
- **Avatary i inicjały** w przebudowanym UI nie stanowią dowodu implementacji przesyłania zdjęcia profilowego. Zakres w przygotowaniu opisuje [lista ograniczeń](Limitations-and-roadmap).

## Weryfikacja zmian

Podstawowe komendy i wymagane środowisko: [Uruchomienie lokalne](Local-development). Strategia i zakres testów: [Testy i jakość](Testing-and-quality).

Przy zmianie klienta sprawdź co najmniej: konto jednej osoby, rodzica działającego dla dziecka, konto klienta i trenera, odmowę operacji przez backend, zmianę profilu z otwartym arkuszem, pusty wynik, błąd sieci oraz konflikt wersji. Testy widgetów bez Firebase wykorzystują podmienione repozytoria/providery; ich powodzenie nie zastępuje testu systemowych uprawnień i integracji na urządzeniu.

## Źródła implementacji

- [Router i powłoki ról](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/app/router/app_router.dart), [nagłówki i nawigacja klienta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/app/shell/client_shell.dart).
- [Sesja Firebase](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/core/auth/firebase_auth_repository.dart), [kontroler sesji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/core/auth/auth_controller.dart), [Dio](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/core/network/dio_provider.dart).
- [Kalendarz klienta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/schedule/presentation/client/client_classes_screen.dart), [Karnety](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/passes/presentation/passes_screen.dart), [historia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/trainings/presentation/training_history_screen.dart).
- [Treningi trenera](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/trainings/presentation/trainings_screen.dart), [karta podopiecznego](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/trainings/presentation/trainee_overview_screen.dart), [lokalna preferencja rodziny](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/accounts/data/profile_view_preferences.dart).
- [Testy aktualnego kalendarza klienta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/test/features/schedule/client_classes_screen_test.dart), [arkusza zajęć](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/test/features/trainings/class_sheet_test.dart), [preferencji powiadomień](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/test/features/communication/notification_settings_test.dart).
