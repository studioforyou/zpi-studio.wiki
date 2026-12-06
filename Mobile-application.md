# Aplikacja mobilna

Aplikacja Flutter obsługuje klientów i trenerów. Klient kupuje karnety, zapisuje siebie lub dziecko na zajęcia i kontaktuje się z trenerem. Trener prowadzi grafik, obsługuje podopiecznych, obecności i zastępstwa. Obie role korzystają ze wspólnego API; administrator pracuje w [panelu webowym](Admin-application).

## Nawigacja klienta

Dolny pasek zawiera cztery zakładki: **Karnety, Zajęcia, Wiadomości, Profil**. Po wejściu otwierają się Zajęcia. Wybranie zakładki prowadzi do jej ekranu początkowego.

| Ekran | Adres wewnętrzny | Zastosowanie |
| --- | --- | --- |
| Karnety | `/client/passes` | „Moje karnety” i „Kup karnet”, wybór osoby z rodziny, ważność, wejścia, odróbki i zakup. |
| Zajęcia | `/client/schedule` | Wspólny kalendarz: „Moje” obejmuje własne zapisy i personalne, a „Wszystkie” ofertę zajęć grupowych. |
| Historia treningów | `/client/schedule/history` | Miesięczna historia zajęć i wejść, dla jednej osoby lub rodziny. |
| Szczegóły zajęć | `/client/schedule/classes/:eventId` | Arkusz z warunkami zapisu, finansowaniem, listą rezerwową i odwołaniem. |
| Wiadomości | `/client/messages` | Rozmowy i załączniki. |
| Profil | `/client/profile` | Dane osoby, wybór roli/profilu, dokumenty i ustawienia. |
| Dokumenty i zgody | `/client/profile/documents` | Treść dokumentów oraz akceptacje dla siebie lub dziecka. |
| Powiadomienia | `/client/notifications` | Skrzynka otwierana dzwonkiem w nagłówkach zakładek. |
| Preferencje powiadomień | `/client/profile/notifications` | Osobne ustawienia kanałów push i skrzynki dla roli klienta. |

Kalendarz ma pasek tygodnia, rozwijany miesiąc, listę dni i filtry. Początkowa lista obejmuje dwa tygodnie; można ją rozszerzać. Szczegóły wydarzenia oraz wybór uczestnika otwierają się nad kalendarzem.

Historia treningów rozdziela zajęcia od operacji na wejściach. Miesięczna historia wejść pobiera `includeUpcoming=false` i pozwala wybrać miesiąc oraz osobę. Arkusz wejść konkretnego karnetu używa `includeUpcoming=true`, dzięki czemu pokazuje również przyszłe wykorzystanie tego karnetu.

## Nawigacja trenera

| Ekran | Adres wewnętrzny | Zastosowanie |
| --- | --- | --- |
| Grafik | `/trainer/schedule` | Dzienny, tygodniowy i miesięczny widok przypisanych zajęć grupowych, personalnych i konsultacji. |
| Nowy termin | `/trainer/schedule/new-class`, `/trainer/schedule/new-personal-training`, `/trainer/schedule/new-consultation` | Planowanie zajęć z kontrolą dostępności i konfliktów. |
| Treningi | `/trainer/trainings` | Podopieczni i Zastępstwa. Zakładka Grupy jest oznaczona „wkrótce”; stałymi grupami zarządza administrator. |
| Karta podopiecznego | `/trainer/trainings/trainees/:customerId` | Pakiet, historia spotkań, karta treningowa i profil uczestnika. |
| Zastępstwa | `/trainer/trainings/substitutions` | Dostępne oferty, zgłoszenie gotowości i własne kandydatury. |
| Wiadomości | `/trainer/messages` | Rozmowy z podopiecznymi i grupami. Dzwonek prowadzi do `/trainer/messages/notifications`. |
| Profil i dostępność | `/trainer/profile`, `/trainer/profile/availability` | Dane trenera, dostępność i nieobecności. Lista nieobecności: `/trainer/profile/availability/time-off`. |
| Preferencje powiadomień | `/trainer/profile/notifications` | Ustawienia kanałów dla roli trenera. |

Lista podopiecznych pokazuje skrót pakietu i najbliższego terminu. Karta osoby ma zakładki **Pakiet, Historia, Karta, Profil**. Plan całego tygodnia dla wszystkich podopiecznych jest dostępny w głównym Grafiku.

## Logowanie i wybór osoby

1. Firebase Authentication sprawdza e-mail i hasło.
2. Aplikacja pobiera `GET /api/v1/me` z kontekstem konta, ról, uprawnień i profili.
3. Aktywne konto z rolą `CLIENT` lub `TRAINER` uzyskuje dostęp do odpowiedniej części aplikacji.
4. Przy kilku dostępnych rolach lub profilach użytkownik wybiera kontekst pracy. Wybór jest zapamiętywany na urządzeniu osobno dla konta i sprawdzany podczas odtwarzania sesji.

Rodzic korzysta z roli `CLIENT`. Działa własnym kontem w imieniu dziecka, a backend przy każdej operacji sprawdza opiekę nad wybranym profilem. Rezerwacja, karnet i zgoda należą do uczestnika; konto rodzica pozostaje wykonawcą operacji.

Filtr rodziny w kalendarzu wybiera osoby widoczne na ekranie. Aktywny profil sesji pozostaje bez zmian, a szczegóły konkretnego wydarzenia otrzymują własny zakres uczestnika. Wybór osoby w Karnetach określa właściciela przeglądanego lub kupowanego karnetu. Lokalna preferencja pokazywania powiązanych profili steruje widokiem rodzinnym; relacje opieki i uprawnienia przechowuje serwer.

## Organizacja kodu

| Katalog | Odpowiedzialność |
| --- | --- |
| `lib/app` | Uruchomienie Firebase, konfiguracja, router, powłoki ról, motywy i przejścia z push. |
| `lib/core/auth` | Logowanie, odtwarzanie i kończenie sesji, mapowanie `/me`, zapis wyboru roli/profilu. |
| `lib/core/network` | Dio, token autoryzacji i wspólne błędy API. |
| `lib/core/push` | FCM, zgoda systemowa i rejestracja urządzenia. |
| `lib/features/<obszar>/data` | Modele, wywołania API, repozytoria i providery obszaru. |
| `lib/features/<obszar>/presentation` | Ekrany, arkusze i komponenty obszaru. |
| `lib/shared/widgets/client`, `lib/app/theme/client` | Wspólne komponenty i tokeny wyglądu klienta. |
| `lib/l10n/app_pl.arb` | Polskie teksty; `lib/l10n/generated` jest generowany podczas budowania. |

**Riverpod** zarządza zależnościami i stanem, a **GoRouter** nawigacją. `app_router.dart` reaguje na zmiany autoryzacji. Klient i trener mają osobne powłoki interfejsu korzystające ze wspólnych usług danych.

## API, odświeżanie i błędy

Dio pobiera adres serwera z `AppConfig`. Limit połączenia i odbioru wynosi 10 sekund. Interceptor dołącza Firebase ID token w `Authorization: Bearer ...`; SDK Firebase odpowiada za jego odświeżanie. Odpowiedź `401` kończy sesję aplikacji. Błędy biznesowe są tłumaczone na komunikaty danego przepływu. [Kontrakt API](API-Convention) opisuje format odpowiedzi i kodów błędów.

Providery danych uwzględniają konto, rolę lub uczestnika zgodnie z funkcją. Zapis na zajęcia unieważnia m.in. dostępność miejsc, rezerwacje i saldo karnetu. Ekrany obsługują ładowanie, pusty wynik, błąd oraz ręczne odświeżanie. Powrót na pierwszy plan odświeża m.in. kartę podopiecznego i dane zależne od czasu.

Otwarta konwersacja jest odpytywana co 5 sekund, a licznik nieprzeczytanych wiadomości co 30 sekund. Push może dodatkowo odświeżyć skrzynkę i otworzyć powiązany ekran. Operacje biznesowe wymagają połączenia z API; aplikacja nie kolejkuje poleceń do późniejszego zapisu offline.

## Reguły interfejsu

| Obszar | Zachowanie |
| --- | --- |
| Odwołanie | Przed zatwierdzeniem pokazuje skutek zwrócony przez serwer. Zmiana warunków wymaga ponownego potwierdzenia aktualnej konsekwencji. |
| Karta treningowa | Jest współdzielona przez trenerów uczestnika. Przy konflikcie wersji ekran pokazuje nowsze dane i zachowuje edytowane pola do ponownego zapisu. |
| Dane zdrowotne | Wymagają uprawnienia trenera oraz zgody zapisanej na jego przypisaniu do podopiecznego. |
| Załączniki | Mają postęp wysyłania, kontrolę typu i rozmiaru, autoryzowane pobieranie oraz ograniczony cache. |
| Powiadomienia | Push i skrzynka mają osobne preferencje konta i roli. Rezerwacja działa niezależnie od systemowej zgody na push. |
| Avatary | Interfejs wykorzystuje m.in. inicjały; przesyłanie zdjęć profilowych pozostaje w zakresie rozwoju. |

Konfigurację urządzeń i ograniczenia push na iOS opisuje [komunikacja](Notifications).

## Sprawdzanie aplikacji

Podstawowe przypadki obejmują konto jednej osoby, rodzica działającego dla dziecka, konto dwurołowe, zmianę uczestnika z otwartym arkuszem, pusty wynik, odmowę dostępu, błąd sieci i konflikt wersji. Testy widgetów korzystają z podmienionych repozytoriów i providerów; integrację Firebase i uprawnienia systemowe sprawdza się na urządzeniu lub emulatorze.

Komendy: [Uruchomienie lokalne](Local-development). Zakres testów: [Testy i jakość](Testing-and-quality).

## Źródła implementacji

- [Router i powłoki ról](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/app/router/app_router.dart), [nagłówki i nawigacja klienta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/app/shell/client_shell.dart).
- [Sesja Firebase](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/core/auth/firebase_auth_repository.dart), [kontroler sesji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/core/auth/auth_controller.dart), [Dio](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/core/network/dio_provider.dart).
- [Kalendarz klienta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/schedule/presentation/client/client_classes_screen.dart), [Karnety](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/passes/presentation/passes_screen.dart), [historia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/trainings/presentation/training_history_screen.dart).
- [Treningi trenera](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/trainings/presentation/trainings_screen.dart), [karta podopiecznego](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/trainings/presentation/trainee_overview_screen.dart), [lokalna preferencja rodziny](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/features/accounts/data/profile_view_preferences.dart).
- [Testy aktualnego kalendarza klienta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/test/features/schedule/client_classes_screen_test.dart), [arkusza zajęć](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/test/features/trainings/class_sheet_test.dart), [preferencji powiadomień](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/test/features/communication/notification_settings_test.dart).
