# Panel administratora

Panel React służy do obsługi studia: kont, oferty, grafiku, karnetów, komunikacji i raportów. Korzysta ze wspólnego backendu oraz modelu danych [aplikacji mobilnej](Mobile-application).

## Dostęp i sesja

Panel jest przeznaczony dla aktywnych kont z rolą `ADMIN`. Logowanie, reset hasła i przyjęcie zaproszenia są publiczne; pozostałe strony chroni `RequireAuth`.

`FirebaseAuthService` uwierzytelnia użytkownika w Firebase i pobiera `GET /api/v1/me`. Backend dostarcza status konta i role. Odrzucenie dostępu kończy także częściową sesję Firebase. SDK odświeża ID token, a wspólny klient API dodaje go do żądań. Odpowiedź `401` wylogowuje użytkownika. Zmiana hasła wymaga potwierdzenia bieżącego hasła w Firebase.

Backend sprawdza uprawnienia do operacji i konkretnego zasobu przy każdym żądaniu. Zasady dostępu opisuje [Security](Security).

## Mapa panelu

Po zalogowaniu otwiera się **Grafik**. Szczegóły zasobów i formularze często korzystają z szuflad lub modali. Zakładki i część filtrów zapisują stan w adresie, co pozwala udostępnić wybrany widok innemu administratorowi.

| Ekran | Adres | Zakres pracy |
| --- | --- | --- |
| Grafik | `/schedule` | Zajęcia grupowe, personalne, konsultacje i blokady; filtry, szczegóły, zapisy, obecności i historia zmian. |
| Sale | `/rooms` | Zasoby sal i dostępność do planowania. |
| Konta | `/accounts` | Wyszukiwanie i zapraszanie użytkowników, profile, status oraz dostęp. |
| Szczegóły konta | `/accounts/:accountId` | Dane wybranego profilu, dostęp i historia konta. `?profile=` wybiera profil rodziny/pracownika. |
| Role | `/accounts/roles` | Role, uprawnienia i ich konfiguracja. |
| Historia kont | `/accounts/history` | Zmiany statusu, ról i uprawnień z filtrami konta, autora, kategorii i dat. |
| Karnety | `/passes` | Oferta, karnety uczestników oraz zasady odrabiania. |
| Treningi | `/trainings` | Rodzaje zajęć, przypisania podopiecznych i stałe grupy. Zakładki sterowane przez `?tab=`. |
| Stała grupa | `/trainings/groups/:groupId` | Skład, serie, przyszłe terminy i wyniki automatycznych zapisów. |
| Niezgodności | `/disputes` | Decyzje w sporach personalnych i skutki dla wejścia. |
| Urlopy | `/time-off` | Nieobecności, wnioski do decyzji i pokrycie terminów zastępstwami. |
| Zastępstwa | `/substitutions` | Oferty, kandydatury, przypisanie i zakończenie obsługi zastępstwa. |
| Komunikacja | `/communication` | Ogłoszenia, typy i szablony powiadomień oraz historia wysyłek. |
| Statystyki | `/statistics` | Przegląd, frekwencja, losy zapisów, godziny, rozliczenia, klienci i sprzedaż. |
| Status systemu | `/system` | Podstawowe informacje środowiska i stan połączenia. |

## Grafik i historia wydarzenia

Wydarzenie ma własny termin, sale, prowadzącego, asystentów, pojemność i status. Seria cykliczna tworzy kolejne terminy; zmiana serii i edycja jednego wystąpienia są odrębnymi operacjami. Planowanie sprawdza dostępność, konflikty zasobów i kadry oraz kwalifikacje.

W szczegółach terminu administrator obsługuje uczestników, koryguje obecność i wykonuje dostępne zmiany organizacyjne. Edycja godziny, sali i kadry dotyczy przyszłych wydarzeń ze statusem `SCHEDULED`.

**Historia zmian** zbiera autora, czas oraz wartości przed i po zmianie dla całej instancji: godziny, sal, kadry, tytułu, pojemności, statusu, widoczności i pól właściwych danemu rodzajowi wydarzenia. Rozwinięcie sekcji pobiera pięć pierwszych wpisów; kolejne można odsłonić. Historia pozwala wyjaśnić zmianę konkretnego terminu, np. kto przeniósł go do innej sali.

## Konta i profile

Konto służy do logowania, a profile opisują osoby. W szczegółach konta administrator wybiera profil klienta, pracownika albo dziecka. Dla dziecka dostępne są jego dane; zakładki Dostęp i Historia konta dotyczą kont logowania i są w tym kontekście wyłączone.

Zmiany ról, uprawnień i statusu trafiają do historii. Widok globalny pozwala wyszukać autora i kategorię zmiany, a historia w szczegółach konta zawęża wynik do konkretnego użytkownika. Użycie wejść jest przechowywane oddzielnie w historii karnetu.

## Karnety i oferta

W **Karnetach** administrator zarządza produktami, karnetami uczestników i zasadami odrabiania. Może przypisać karnet, przedłużyć lub zawiesić ważność oraz skorygować saldo. Podgląd korekty pokazuje saldo bieżące, nowe saldo i różnicę; powód operacji zostaje w historii.

Zakup i rezerwacja zachowują istotne warunki historyczne, dlatego zmiana produktu w ofercie obowiązuje zgodnie z regułami danego procesu. Powiązania opisuje [model domeny](Domain-model-and-modules).

## Grupy stałe

**Treningi → Grupy** łączą listę członków z seriami zajęć. Członkostwo określa osoby przeznaczone do automatycznego zapisu, a rezerwacja zapisuje udział w konkretnym terminie.

Automatyzacja pracuje w horyzoncie grupy lub studia. Dla każdego terminu sprawdza karnet, wymagane dokumenty, wiek i miejsce. Wyniki prób pozwalają administratorowi znaleźć pominięte osoby i usunąć przyczynę, np. brak ważnego karnetu. [Przepływ grup](Business-workflows) opisuje cały proces.

## Nieobecności i zastępstwa

Po zatwierdzeniu nieobecności system tworzy oferty zastępstw dla wybranych zajęć grupowych i personalnych. Administrator widzi pokrycie całego okresu i może wspólnie obsłużyć wiele terminów. Dostępność i konflikty są oceniane dla każdego z nich.

Konsultacje oraz odznaczone zajęcia trafiają do **Do decyzji studia**. Administrator ustala dla nich dalszy przebieg ręcznie. Kandydatura innego trenera prowadzi do przypisania zgodnie z trybem akceptacji studia. Dopiero przypisanie zastępcy zmienia obsadę wydarzenia.

## Niezgodności personalne

W **Niezgodnościach** administrator sprawdza zgłoszenie klienta, źródło wejścia i dostępne skutki decyzji. Może zatwierdzić zwrot, odróbkę albo pozostawić dotychczasowe rozliczenie. Dostępność opcji wynika z finansowania i stanu rezerwacji. Uzasadnienie, autor i wynik pozostają w historii.

## Raporty i rozliczenia

Statystyki pokazują bieżące dane o działalności studia. Raport godzin odczytuje zakończone terminy z grafiku. Miesięczne rozliczenie zachowuje zatwierdzoną podstawę i uzgodnioną kwotę, a rejestr wypłat zapisuje wykonane płatności. Reguły liczenia i eksporty opisuje [Raportowanie i rozliczenia](Reporting-and-settlements).

Dokumenty i zgody klient akceptuje w aplikacji mobilnej. Administracyjne publikowanie ich wersji pozostaje w zakresie [rozwoju systemu](Limitations-and-roadmap).

## Organizacja klienta web

| Obszar | Odpowiedzialność |
| --- | --- |
| `src/app` | Providery, router, układ administratora, motyw i QueryClient. |
| `src/features` | Ekrany oraz logika kont, autoryzacji, grafiku, kadry, karnetów, komunikacji, sporów i statystyk. |
| `src/shared/api` | Wspólny klient HTTP, Problem Details i typ błędu. |
| `src/shared/config` | Konfiguracja środowiska. |
| `src/shared/i18n/pl.ts` | Polskie teksty panelu. |
| `src/test` | Testy komponentów, reguł widoku, obsługi API i eksportów. |

React Router obsługuje nawigację. TanStack Query przechowuje dane serwera, a lokalny stan React formularze i modale. Mutacje aktualizują lub unieważniają klucze zapytań. Globalnie wyłączono automatyczne ponawianie zapytań i odświeżanie po odzyskaniu fokusu; poszczególne widoki mają własne akcje odświeżenia i polityki cache.

Statystyki są ładowane przy pierwszym wejściu. PDF i fonty są importowane dopiero podczas eksportu. Wspólne helpery formatowania i typy są wykorzystywane między obszarami `features`.

## Transport i obsługa błędów

Żądania używają relatywnych ścieżek `/api/...`. W dev Vite przekazuje `/api` i `/actuator` do backendu. Na wdrożeniu routing zapewnia serwer lub reverse proxy; `API_PROXY_TARGET` konfiguruje serwer developerski.

`apiFetch` obsługuje JSON, tekst, odpowiedzi `204` oraz `AbortSignal`. Odpowiedź `application/problem+json` mapuje na `ApiError`. Panel komunikuje się z bazą i magazynem plików przez API.

Przy `VERSION_CONFLICT` należy pobrać świeże dane i ponownie przedstawić formularz. Po utracie odpowiedzi podczas zapisu trzeba najpierw sprawdzić aktualny stan, aby uniknąć ponownego wykonania operacji.

## Sprawdzanie panelu

Podstawowe przypadki to poprawny zapis, brak uprawnień, puste dane, niedostępny backend i równoległa edycja w dwóch kartach. Dla grafiku sprawdza się różne rodzaje wydarzeń, dla kont także profil dziecka, a dla rozliczeń ponowienie zapisu z tym samym identyfikatorem operacji.

Konfiguracja: [Środowisko lokalne](Local-development). Testy routera, kont, grafiku, historii, grup, urlopów, zastępstw, sporów i raportów opisuje [strategia testowania](Testing-and-quality).

## Źródła implementacji

- [Router](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/app/router.tsx), [adresy](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/app/paths.ts), [menu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/app/layout/navigation.ts).
- [Kompozycja aplikacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/app/App.tsx), [klient HTTP](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/shared/api/apiClient.ts), [QueryClient](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/app/queryClient.ts).
- [Kontrola sesji Firebase](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/auth/FirebaseAuthService.ts), [ochrona stron](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/auth/RequireAuth.tsx).
- [Szczegóły konta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/accounts/AccountDetailsPage.tsx), [historia wydarzenia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/schedule/EventHistorySection.tsx), [grupy stałe](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/trainings/TrainingsPage.tsx).
- [Testy nawigacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/test/routeGuard.test.tsx), [zdarzeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/test/eventHistory.test.tsx), [grup](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/test/trainingGroups.test.tsx).
