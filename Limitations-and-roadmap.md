# Ograniczenia i dalszy rozwój

StudioForYou obsługuje codzienną pracę jednego studia. Dalszy rozwój obejmuje rozszerzenie integracji, automatyzację rozliczeń oraz przygotowanie pełnego procesu dystrybucji aplikacji.

## Zakres funkcjonalny

| Obszar | Obecne rozwiązanie | Rozszerzenie |
| --- | --- | --- |
| Płatności | Zamówienie aktywuje karnet po symulowanej płatności `MOCK`. | Rzeczywisty operator, weryfikacja płatności i obsługa webhooków. |
| Rozliczenia | Godziny wynikają z grafiku, kwota jest uzgadniana ręcznie, a wykonane wypłaty są wpisywane do ewidencji. | Stawki, szersze reguły naliczania i integracja księgowa. |
| Czas pracy | Raport obejmuje prowadzenie i asystę przy zakończonych zajęciach, także historyczne przydziały. | Ewidencja dyżurów i pracy poza grafikiem zajęć. |
| Wiele studiów | Jedno wdrożenie obsługuje jedną instancję studia. | Zarządzanie wieloma studiami i izolacja ich danych. |
| Konfiguracja | Ustawienia są dostępne przez dane studia i wyspecjalizowane operacje poszczególnych obszarów. | Pełny edytor wszystkich ustawień w panelu. |
| Grupy | Członkostwem i automatycznymi zapisami zarządza administrator. Mobilna sekcja grup trenera jest ograniczona. | Pełna obsługa grup w interfejsie trenera. |
| Dokumenty | Klient przegląda i akceptuje wersje dokumentów, a opcjonalne zgody może wycofać. | Panel publikowania i zarządzania dokumentami. |
| Kalendarze | Grafik jest dostępny wewnątrz aplikacji. | Synchronizacja z zewnętrznymi kalendarzami. |

Powiązane zadania: [płatności i oferta](https://github.com/studioforyou/zpi-studio/issues), [wiele studiów #305](https://github.com/studioforyou/zpi-studio/issues/305), [konfiguracja #304](https://github.com/studioforyou/zpi-studio/issues/304), [kalendarze #121](https://github.com/studioforyou/zpi-studio/issues/121).

## Przygotowanie wdrożenia docelowego

| Obszar | Prace do wykonania |
| --- | --- |
| Środowiska | Rozszerzenie konfiguracji Terraform i procedur wdrożenia ze stage o środowisko produkcyjne. |
| Panel webowy | Hosting panelu, konfiguracja routingu API i publicznych adresów zaproszeń. |
| Android | Podpisywanie wydania właściwym kluczem i proces dystrybucji; obecny wariant release korzysta z podpisu debug. |
| iOS | Konfiguracja Apple Developer/APNs i sprawdzenie dostarczania push na urządzeniach, [#238](https://github.com/studioforyou/zpi-studio/issues/238). |
| Kopie zapasowe | Wspólna procedura odtworzenia PostgreSQL, plików GCS i konfiguracji usług. |
| Zadania okresowe | Niezawodne wygaszanie ofert kolejki przy skalowaniu Cloud Run do zera oraz monitoring poszczególnych części joba. |

Procedury uruchomienia i utrzymania opisują [infrastruktura](Infrastructure), [CI/CD](CI-CD-process) i [diagnostyka](Operations).

## Doskonalenie istniejących funkcji

Backlog zawiera zadania dotyczące czytelności i spójności codziennych przepływów:

- [#309](https://github.com/studioforyou/zpi-studio/issues/309): prezentacja zasad odrabiania przy ofercie karnetu.
- [#249](https://github.com/studioforyou/zpi-studio/issues/249): odświeżanie zmienionych danych podopiecznego w widoku trenera.
- [#256](https://github.com/studioforyou/zpi-studio/issues/256): obsługa zdjęcia profilowego.
- [#259](https://github.com/studioforyou/zpi-studio/issues/259) i [#260](https://github.com/studioforyou/zpi-studio/issues/260): informacja o odczycie i ostatniej aktywności w komunikacji.
- [#279](https://github.com/studioforyou/zpi-studio/issues/279): spójność minimalnej liczby uczestników.
- [#286](https://github.com/studioforyou/zpi-studio/issues/286): oznaczanie autora wiadomości z konta obsługującego kilka profili.
- [#251](https://github.com/studioforyou/zpi-studio/issues/251) i [#252](https://github.com/studioforyou/zpi-studio/issues/252): rozszerzenie operacji usuwania i przesuwania wydarzeń.

Aktualny przebieg prac znajduje się w [Issues](https://github.com/studioforyou/zpi-studio/issues) i [Pull requests](https://github.com/studioforyou/zpi-studio/pulls).

## Rozwój techniczny

W backendzie warto stopniowo zastępować odczyty tabel między modułami publicznymi kontraktami właścicieli danych. Ułatwi to zmiany schematu i utrzymanie granic odpowiedzialności.

Kolejne etapy testowania obejmują zintegrowane przebiegi obu klientów, urządzenia Android/iOS, dostarczanie powiadomień, pomiary obciążenia i próby odtworzenia danych. Ustalanie docelowych parametrów dostępności i czasu odtworzenia powinno uwzględniać rzeczywiste potrzeby studia oraz wyniki tych prób.

Zasady obecnej architektury opisują [moduły backendu](Backend-modules), a dobór testów i polecenia zawiera [strategia testowania](Testing-and-quality).
