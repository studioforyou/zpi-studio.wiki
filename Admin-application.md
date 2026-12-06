# Panel administratora

Panel React służy do obsługi studia: kont i dostępu, oferty, grafiku, karnetów, komunikacji oraz raportów. Korzysta z tego samego backendu i modelu danych co [aplikacja mobilna](Mobile-application).

Opis odpowiada `main` [`22b98bc`](https://github.com/studioforyou/zpi-studio/commit/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026 r. Przebudowa panelu z PR #312 jest nadal osobnym, otwartym zakresem. Poniższe adresy i nawigacja opisują działającą wersję sprzed tej przebudowy.

## Dostęp i sesja

Publiczne są logowanie, reset hasła i przyjęcie zaproszenia. Pozostałe strony są pod `RequireAuth`. Panel akceptuje sesję aktywnego konta z rolą `ADMIN`; rola `TRAINER` lub samo udane logowanie Firebase nie wystarcza.

`FirebaseAuthService` najpierw uwierzytelnia użytkownika w Firebase, następnie pobiera `GET /api/v1/me`. Status i role biznesowe pochodzą z backendu. Przy odrzuceniu dostępu panel wylogowuje także częściową sesję Firebase. SDK odświeża ID token; wspólny klient API dodaje go do żądań. Odpowiedź `401` usuwa sesję panelu. Zmiana hasła wymaga ponownego potwierdzenia bieżącego hasła w Firebase.

Kontrola widoczności i routera jest wygodą interfejsu. [Backend niezależnie sprawdza uprawnienia](Security), w tym uprawnienia do konkretnej operacji i danych uczestnika.

## Mapa panelu

Po zalogowaniu otwiera się Grafik. Nie ma jeszcze pulpitu i nowego grupowanego menu z otwartego redesignu web.

| Ekran | Adres | Zakres pracy |
| --- | --- | --- |
| Grafik | `/schedule` | Terminy grupowe, personalne, konsultacje i blokady; filtry, szczegóły wydarzenia, zapisy, obecności i historia zmian. |
| Sale | `/rooms` | Zasoby sal i ich dostępność dla planowania. |
| Konta | `/accounts` | Wyszukiwanie i zapraszanie użytkowników, profile konta, status i dostęp. |
| Szczegóły konta | `/accounts/:accountId` | Dane wybranego profilu, dostęp i historia zmian konta. `?profile=` wybiera profil rodziny/pracownika. |
| Role | `/accounts/roles` | Role, uprawnienia oraz ich konfiguracja. |
| Historia kont | `/accounts/history` | Zmiany statusu, ról i uprawnień z filtrem konta, autora, kategorii i dat. |
| Karnety | `/passes` | Oferta karnetów, karnety przypisane uczestnikom i zasady odrabiania. |
| Treningi | `/trainings` | Rodzaje zajęć, przypisania podopiecznych oraz stałe grupy. Zakładki sterowane przez `?tab=`. |
| Stała grupa | `/trainings/groups/:groupId` | Skład grupy, powiązane serie, przyszłe terminy i wyniki automatycznych zapisów. |
| Niezgodności | `/disputes` | Decyzje w sporach dotyczących treningów personalnych i wynik rozliczenia wejścia. |
| Urlopy | `/time-off` | Nieobecności kadry, wnioski do decyzji i pokrycie terminów zastępstwami. |
| Zastępstwa | `/substitutions` | Oferty, zgłoszenia kandydatów, przypisanie i zakończenie obsługi zastępstwa. |
| Komunikacja | `/communication` | Ogłoszenia, typy/szablony powiadomień oraz historia wysyłek. |
| Statystyki | `/statistics` | Przegląd, frekwencja, losy rezerwacji, godziny, rozliczenia, aktywność klientów, nieaktywni klienci i sprzedaż. |
| Status systemu | `/system` | Sprawdzenie połączenia i podstawowych informacji środowiska. Nie zastępuje monitoringu infrastruktury. |

Szczegóły i akcje często otwierają szufladę lub modal zamiast nowej strony. Stan zakładek i filtrów zapisany w URL można udostępnić innej uprawnionej osobie; nie zmienia to autoryzacji żądania.

## Codzienne zadania administratora

### Grafik i konkretna instancja zajęć

Wydarzenie ma własny termin, sale, prowadzącego/asystentów, pojemność i status. Seria cykliczna jest źródłem kolejnych terminów; edycja jednego wystąpienia i zmiana serii to różne operacje. Przy planowaniu backend weryfikuje konflikt sal, czasu i prowadzących oraz wymagane kwalifikacje.

W szczegółach terminu administrator może obsłużyć uczestników, obecność, zmianę lub odwołanie zajęć. **Historia zmian wydarzenia** jest jednym panelem dla całej instancji: pokazuje autora i czas oraz wartości przed/po dla godziny, sal, kadry, tytułu, pojemności, statusu, widoczności i pól właściwych danemu rodzajowi wydarzenia. Dane pobierane są po rozwinięciu sekcji; początkowo widać pięć wpisów, a kolejne można odsłonić.

Historia wydarzenia odpowiada na pytanie „co zmieniono w tym terminie”. Nie jest historią frekwencji uczestnika ani historią dostępu do jego konta.

### Konta i profile

Konto jest tożsamością logowania, a profile opisują osoby. W szczegółach konta przełącznik pozwala wybrać profil klienta, pracownika albo dziecka. Zmiana osoby zaczyna od jej danych. Dziecko nie otrzymuje osobnego logowania ani własnych ról konta: zakładki Dostęp i Historia konta są dla tego profilu niedostępne.

Zmiany ról, uprawnień i statusu są audytowane. Historia globalna pozwala znaleźć autora i kategorię zmiany; historia w szczegółach zawęża wynik do konkretnego konta. Nie należy utożsamiać tej historii z rejestrem użycia wejść z karnetu.

### Karnety i oferta

W Karnetach rozdzielone są definicje produktów, egzemplarze przypisane uczestnikom oraz zasady odrabiania. Administrator może zmieniać ofertę, przypisać karnet, przedłużać lub zawieszać ważność oraz korygować saldo. Historia karnetu pokazuje skutki operacji; korekta powinna mieć powód, a jej podgląd rozróżnia saldo obecne, saldo po zmianie i różnicę.

Zmiana oferty nie oznacza bezwarunkowego przeliczenia wszystkich historycznych zakupów. Reguły obowiązujące konkretną rezerwację lub zakup mogą być zapisane jako warunki historyczne; opis granic zawiera [model domeny](Domain-model-and-modules).

### Grupy stałe

Treningi → Grupy obejmują członkostwo i powiązane serie. Przypisanie osoby do stałej grupy nie jest tym samym rekordem co rezerwacja pojedynczego terminu. Automatyczny zapis obejmuje horyzont grupy/studia i nadal podlega warunkom karnetu, dokumentów, wieku oraz dostępności miejsca. Administrator widzi także przypadki pominięte lub wymagające reakcji. Szczegóły procesu: [Przepływy biznesowe](Business-workflows).

### Nieobecności, zastępstwa i spory

- Zatwierdzenie nieobecności może uruchomić poszukiwanie zastępstw dla wybranych terminów. Lista pokrycia pozwala obsłużyć wiele terminów wspólnie, ale każdy jest walidowany oddzielnie.
- Konsultacje i odznaczone zajęcia mają stan **Do decyzji studia**. Nie zostają przez to automatycznie odwołane.
- Zgłoszenie innego trenera do zastępstwa nie jest jeszcze przypisaniem go do wydarzenia, jeśli studio wymaga akceptacji.
- Spór personalny rozstrzyga administrator. Interfejs prezentuje dozwolone skutki na podstawie aktualnego źródła wejścia: zwrot, odróbka albo brak zmiany. Decyzja zawiera uzasadnienie i zostaje w historii.

### Raporty i rozliczenia

Dane analityczne służą do kontroli działalności. Ewidencja godzin i zapis miesięcznego rozliczenia są różnymi obiektami: raport jest aktualnym odczytem grafiku, rozliczenie zachowuje zatwierdzony obraz. Sposób liczenia, eksporty i historię wypłat opisuje [Raportowanie i rozliczenia](Reporting-and-settlements).

W tej wersji panel nie ma ekranu publikowania dokumentów i zarządzania ich wersjami. Dokumenty/zgody działają po stronie klienta mobilnego i reguł zapisów; brak administracyjnego CRUD w UI jest osobnym ograniczeniem zakresu, a nie ukrytą zakładką Komunikacji.

## Architektura klienta web

| Obszar | Odpowiedzialność |
| --- | --- |
| `src/app` | Kompozycja providerów, router, układ administratora, motyw i konfiguracja QueryClient. |
| `src/features` | Ekrany i logika funkcji: konta, autoryzacja, grafik, kadra, karnety, treningi, komunikacja, spory i statystyki. |
| `src/shared/api` | Wspólny klient HTTP, Problem Details i typ błędu. |
| `src/shared/config` | Odczyt konfiguracji środowiska. |
| `src/shared/i18n/pl.ts` | Teksty panelu; bieżący UI jest po polsku. |
| `src/test` | Testy komponentów, reguł widoku, obsługi API i eksportów. |

React Router odpowiada za nawigację. TanStack Query przechowuje dane serwera i ich stany, a lokalny stan React obsługuje m.in. formularze i otwarte modale. Mutacje aktualizują lub unieważniają odpowiednie klucze zapytań. Globalnie wyłączono automatyczne ponawianie zapytań oraz odświeżanie przy samym odzyskaniu fokusu okna; poszczególne widoki mają własne akcje odświeżenia i polityki cache.

Statystyki są ładowane leniwie przy pierwszym wejściu. Biblioteka PDF i fonty są pobierane dynamicznie dopiero przy eksporcie; nie zwiększają początkowego pakietu każdej strony. Dodatkowe współdzielenie helperów formatowania czy typów między obszarami jest widoczne w kodzie; podział `features` nie oznacza, że w aktualnym repozytorium wszystkie importy między funkcjami są mechanicznie zakazane.

## Transport i bezpieczeństwo widoku

Żądania korzystają z relatywnych ścieżek `/api/...`. W dev Vite przekazuje `/api` i `/actuator` do skonfigurowanego backendu. W opublikowanym panelu taki routing musi zapewnić serwer/reverse proxy — samo `API_PROXY_TARGET` działa tylko dla serwera developerskiego.

`apiFetch` obsługuje JSON, tekst i odpowiedzi `204`, przekazuje `AbortSignal` i mapuje odpowiedź `application/problem+json` na `ApiError`. Przerwanie zapytania nie jest pokazywane jako awaria sieci. Panel nie łączy się bezpośrednio z PostgreSQL ani magazynem plików.

Filtry i formularze pomagają uniknąć błędu, ale są sprawdzane ponownie po stronie serwera. Przy `VERSION_CONFLICT` trzeba pobrać bieżące dane i ponownie ocenić operację. Nie należy bez końca ponawiać polecenia ze starą wersją ani interpretować błędu transportu jako dowodu, że zapis na pewno nie nastąpił.

## Jak sprawdzić panel po zmianie

Uruchomienie i konfiguracja: [Środowisko lokalne](Local-development). Weryfikuj zarówno poprawny przebieg, jak i brak uprawnień, puste dane, niedostępny backend oraz konflikt po edycji w dwóch kartach. Dla terminów sprawdź różne rodzaje wydarzeń, dla danych osób także profil dziecka, a dla rozliczeń ponowienie zapisu po utracie odpowiedzi.

Przykłady automatycznej weryfikacji są w testach routera i autoryzacji, kont, grafiku, obecności, historii wydarzeń, grup, urlopów, zastępstw, sporów i raportów. Dokumentacja wskazuje ich istnienie i przedmiot; nie deklaruje ponownego wykonania pełnej baterii testów podczas samego opracowania tej strony.

## Źródła implementacji

- [Router](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/app/router.tsx), [adresy](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/app/paths.ts), [menu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/app/layout/navigation.ts).
- [Kompozycja aplikacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/app/App.tsx), [klient HTTP](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/shared/api/apiClient.ts), [QueryClient](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/app/queryClient.ts).
- [Kontrola sesji Firebase](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/auth/FirebaseAuthService.ts), [ochrona stron](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/auth/RequireAuth.tsx).
- [Szczegóły konta](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/accounts/AccountDetailsPage.tsx), [historia wydarzenia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/schedule/EventHistorySection.tsx), [grupy stałe](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/features/trainings/TrainingsPage.tsx).
- [Testy nawigacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/test/routeGuard.test.tsx), [zdarzeń](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/test/eventHistory.test.tsx), [grup](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src/test/trainingGroups.test.tsx).
