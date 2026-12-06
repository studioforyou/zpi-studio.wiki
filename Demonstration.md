# Scenariusze demonstracyjne

Scenariusze prowadzą przez codzienne zadania klienta, trenera i administratora: zapis uczestnika, obsługę terminu, komunikację oraz rozliczenie pracy.

## Środowisko i konta

Uruchom backend, aplikację mobilną i panel zgodnie z [instrukcją lokalną](Local-development). Korzystaj z testowej bazy i fikcyjnych danych. Przygotuj osobne sesje administratora, klienta i trenera.

| Konto z seeda | Rola | Zastosowanie |
| --- | --- | --- |
| `beata.lis@seed.studioforyou.pl` | Administrator | Grafik, zastępstwa, niezgodności, raporty i rozliczenia. |
| `marek.nowak@seed.studioforyou.pl` | Trener | Podopieczny Tomasz, treningi personalne i zastępstwa. |
| `monika.dabrowska@seed.studioforyou.pl` | Klient i opiekun | Własny profil i dziecko Zosia. |
| `tomasz.lewandowski@seed.studioforyou.pl` | Klient | Pakiet personalny, historia i zgłoszenia niezgodności. |
| `karolina.szymanska@seed.studioforyou.pl` | Trener i klient | Przełączanie ról i oddzielne preferencje. |

Logowanie wymaga użytkowników Firebase z UID powiązanymi z kontami seeda. Dane dostępowe dostarcza osoba zarządzająca środowiskiem. Szczegóły kont opisują [seed README](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/seed/README.md) i [instrukcja bazy](Database-instructions).

Terminy seeda zachowują datę pierwszego uruchomienia. Do zadań zależnych od czasu wybierz nadal aktualny termin, utwórz nowy przez aplikację albo użyj osobnej, świeżo zasilonej bazy. Dane zmienione podczas demonstracji pozostają zapisane.

Dla powiadomień `LOG` pozwala sprawdzić rekord i log wysyłki. Dostawę na telefon sprawdza się z `FCM`, zarejestrowanym urządzeniem i zgodą systemową.

## 1. Rodzic zapisuje dziecko

**Przygotowanie:** Monika ma dostęp do Zosi. W ofercie jest przyszły termin dla wieku dziecka i ważny karnet Zosi na tę usługę. W razie potrzeby administrator przypisuje produkt w panelu.

1. Zaloguj Monikę i otwórz **Zajęcia → Wszystkie**.
2. Wybierz Zosię i termin. Otwórz szczegóły, sprawdź warunki i zaakceptuj wymagane dokumenty.
3. Wybierz karnet Zosi i potwierdź zapis.
4. Otwórz **Moje**, a następnie **Karnety** dla Zosi.
5. Jako prowadzący lub administrator otwórz ten sam termin i listę uczestników.

**Rezultat:** Zosia jest na liście, a rezerwacja i wykorzystanie wejścia należą do jej profilu. Monika pozostaje wykonawcą operacji. Po przełączeniu na Monikę widać jej własne karnety i zapisy.

## 2. Odwołanie zwalnia miejsce z kolejki

**Przygotowanie:** przyszłe pełne zajęcia z włączoną listą rezerwową, aktywna rezerwacja i oczekująca osoba z właściwym karnetem oraz dokumentami. Rezerwacja ma zapisane warunki odwołania. Seed zawiera pełną dwuosobową grupę pole dance; przed użyciem sprawdź jej datę. Tomasz z kolejki musi zaakceptować wymaganą zgodę.

1. Zaloguj oczekującą osobę, otwórz termin i sprawdź pozycję oraz warunki przydziału.
2. Jako zapisana osoba otwórz odwołanie, przeczytaj konsekwencję i zatwierdź.
3. Odśwież kalendarz i historię wejść osoby odwołującej.
4. Przejdź do oczekującego konta. Przy polityce automatycznej sprawdź nową rezerwację; przy ofercie z terminem potwierdź miejsce.
5. Na osobnej rezerwacji odwoływanej po bezpłatnym terminie porównaj wyświetlony skutek.

**Rezultat:** miejsce przechodzi do uprawnionej osoby zgodnie z polityką, a saldo i historia odwołującego odpowiadają pokazanej konsekwencji. Osoba z brakującym dokumentem widzi przeszkodę w przydziale. Przy ofercie potwierdzanej rezerwacja powstaje po akceptacji.

## 3. Klient zgłasza niezgodność treningu personalnego

**Przygotowanie:** zakończony trening Moniki z Markiem, potwierdzony przez trenera, z otwartym oknem zgłoszenia. Na świeżej bazie seed 13 zawiera „Personalny - możliwość zgłoszenia”, rozpoczynający się cztery godziny przed seedowaniem. Jego okno z czasem wygasa. Do przejścia od samego potwierdzenia przygotuj zakończony, niepotwierdzony termin w oknie trenera do 12 godzin po końcu.

1. Marek otwiera **Grafik → termin** lub **Treningi → Podopieczni → Monika** i sprawdza pakiet.
2. Dla niepotwierdzonego terminu oznacza odbycie zajęć.
3. Monika otwiera trening i zgłasza niezgodność z krótkim powodem.
4. Beata otwiera w panelu **Niezgodności**, wybiera zgłoszenie i sprawdza dopuszczalne skutki.
5. Zapisuje decyzję z uzasadnieniem. Monika ponownie otwiera termin i historię wejścia.

**Rezultat:** zgłoszenie ma decyzję administratora, a wejście lub odróbka stan zgodny z jej skutkiem. Zgłoszenie jest dostępne po zakończeniu terminu i potwierdzeniu trenera, domyślnie przez 24 godziny od tego potwierdzenia. Ustawienie studia określa długość okna.

[Reguły treningów personalnych](Business-workflows) opisują finansowanie, odwołania i decyzje.

## 4. Trener zgłasza urlop, studio organizuje zastępstwa

**Przygotowanie:** przyszły okres z kilkoma zajęciami trenera, co najmniej jeden inny trener z kwalifikacjami i wolnym czasem. Dla pokazania ręcznej obsługi wybierz też konsultację lub pozostaw jedne zajęcia odznaczone.

1. Trener otwiera **Profil → Dostępność**, zgłasza nieobecność i wybiera terminy do szukania zastępstw.
2. Odznacza jeden termin i wysyła wniosek.
3. Beata otwiera **Urlopy**, sprawdza wpływ na grafik i zatwierdza wniosek.
4. Inny trener otwiera **Treningi → Zastępstwa** i zgłasza gotowość.
5. Przy trybie wymagającym akceptacji Beata zatwierdza kandydaturę lub przypisuje zastępcę. Sprawdza pokrycie całego okresu.
6. Trenerzy odświeżają swoje grafiki.

**Rezultat:** zastępca otrzymuje przypisane terminy, a uczestnicy zachowują rezerwacje. Zgłaszający urlop widzi własne zgłoszenia oddzielnie od ofert do przejęcia. Odznaczone zajęcia, konsultacje i warsztaty pozostają do ręcznej decyzji studia.

## 5. Rozmowa, załącznik i preferencje kanałów

**Przygotowanie:** dostępna rozmowa Tomasza z Markiem, fikcyjny plik lub zdjęcie oraz konto Karoliny z dwiema rolami. Do próby push przygotuj środowisko FCM; do próby skrzynki wystarczy LOG.

1. Tomasz otwiera **Wiadomości**, wysyła Markowi tekst i załącznik.
2. Marek otwiera rozmowę i pobiera plik.
3. Tomasz w **Profil → Powiadomienia** wyłącza push typu nowej wiadomości, pozostawiając skrzynkę.
4. Marek wysyła kolejną wiadomość. Tomasz sprawdza powiadomienie w aplikacji.
5. Karolina otwiera ustawienia w roli klienta, przełącza na trenera i porównuje osobne wybory kanałów.

**Rezultat:** uczestnicy rozmowy mają dostęp do wiadomości i pliku. Nowe powiadomienia używają wybranych kanałów. Dotychczasowa historia pozostaje widoczna po zmianie preferencji, a wybory klienta i trenera są oddzielne.

## 6. Administrator zmienia termin zajęć

**Przygotowanie:** przyszłe wydarzenie `SCHEDULED`, uczestnik z rezerwacją oraz wolna sala lub inna dozwolona godzina.

1. Beata otwiera **Grafik → termin** i zmienia godzinę, salę lub prowadzącego.
2. Rozwija **Historię zmian**.
3. Sprawdza autora, czas oraz wartości przed i po zmianie.
4. Klient i przypisany trener odświeżają swoje grafiki i sprawdzają nowy termin.
5. Otwierają powiadomienie o zmianie, zgodnie ze swoimi preferencjami.

**Rezultat:** instancja ma nowe parametry, spójne we wszystkich widokach. Jej historia przechowuje zmianę organizacyjną wraz z wykonawcą.

## 7. Administrator przygotowuje ewidencję godzin

**Przygotowanie:** miesiąc z zakończonymi terminami. Seed 34 zawiera prowadzenie, asystę, konsultację, zastępstwo oraz czas bez potwierdzenia. Zależności web są zainstalowane przez `npm ci`.

1. Beata otwiera **Statystyki → Godziny instruktorów** i wybiera miesiąc.
2. Otwiera pracownika i porównuje sumę z listą terminów.
3. Zmienia miesiąc, ustawia własny okres, a następnie włącza „tylko potwierdzone”.
4. Otwiera eksport i wybiera jego osobny pełny miesiąc oraz pracownika albo całą kadrę.
5. Pobiera PDF i CSV oraz otwiera wydruk.

**Rezultat:** podgląd reaguje na filtry, a dokument obejmuje zakres wskazany w konfiguratorze eksportu. Prowadzenie, asysta i niepotwierdzony czas są rozdzielone. Wydruk jest czarno-biały, z jasnymi liniami tabeli.

Konfigurację `pdfmake` i zakres eksportu opisuje [Raportowanie i rozliczenia](Reporting-and-settlements).

## 8. Administrator zapisuje rozliczenie i wypłatę

**Przygotowanie:** pracownik z godzinami w wybranym miesiącu, uzgodniona kwota oraz miesiąc bez istniejącego rozliczenia tej osoby. Do porównania zachowanej podstawy przygotuj zakończony, niepotwierdzony termin w bieżącym miesiącu, nadal w oknie trenera do 12 godzin po końcu.

1. Beata otwiera **Statystyki → Rozliczenia**, wybiera miesiąc, a następnie **Nowe rozliczenie** i pracownika.
2. Sprawdza godziny, decyduje o czasie bez potwierdzenia i zapisuje łączną kwotę miesiąca.
3. Trener potwierdza przygotowany zakończony termin. Beata odświeża raport godzin i porównuje go z zapisaną podstawą rozliczenia.
4. W korekcie zaznacza **Pobierz godziny z aktualnego grafiku**, podaje powód i zapisuje.
5. Dodaje częściową wypłatę. Sprawdza pozostałą kwotę, po czym wycofuje błędny wpis z uzasadnieniem.
6. Otwiera historię korekt i eksport zapisanych rozliczeń.

**Rezultat:** zapisana podstawa zmienia się dopiero przy jawnej korekcie, a historia zachowuje poprzednie zapisy. Wypłata zmniejsza kwotę pozostałą do wypłacenia, a wycofanie zachowuje ślad błędnego wpisu. Studio wykonuje płatność bankową lub gotówkową poza aplikacją.

## Wynik odbioru

Dla wykonanego scenariusza zapisz wersję aplikacji, środowisko, datę, rolę, warunek początkowy i rezultat. Przy błędzie dołącz kroki odtworzenia oraz odnośnik do zgłoszenia. Zasady testów automatycznych i integracyjnych opisuje [Testing-and-quality](Testing-and-quality).
