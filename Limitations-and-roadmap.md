# Ograniczenia i dalszy rozwój

> Stan opisanej implementacji: `main 22b98bc`, 6 grudnia 2026 r. Ta strona jest rejestrem granic, a nie deklaracją, że wszystkie otwarte zgłoszenia zostały ponownie zreprodukowane.

## Granice dostarczonego produktu

| Obszar | Stan obecny | Co z tego wynika |
| --- | --- | --- |
| Płatności | Zamówienie i zakup karnetu wykorzystują `MOCK`. | Brak obciążenia banku, operatora płatności i obsługi rzeczywistego webhooka. |
| Wynagrodzenia | Godziny z grafiku, uzgodniona ręcznie kwota, rewizje i rejestr wypłat. | Brak automatycznych stawek/podatków, przelewów i księgowości. |
| Pracownicy | Raport opiera się na osobach z rolą trenera lub historycznym przydziałem do terminu. | Etykieta „Pracownik” nie oznacza ogólnego systemu czasu pracy recepcji czy administracji. |
| Wiele studiów | Brak działającego panelu administratora wielu studiów i pełnego modelu izolacji SaaS. | #65, #66 i #305 pozostają osobnym zakresem. |
| Ustawienia studia | Odczyt konfiguracji i wyspecjalizowane reguły w działających obszarach. | Brak kompletnego administracyjnego edytora wszystkich ustawień - #304. |
| Grupy trenera w mobile | Zakładka grup jest placeholderem. | Pełne zarządzanie stałymi grupami jest dostępne w panelu, a nie w każdym mobilnym widoku grup. |
| Dokumenty | Wersjonowana treść, akceptacja i cofnięcie opcjonalnych zgód. | Brak pełnego administracyjnego panelu publikacji dokumentów; definicje pochodzą z dostępnych danych/seedów. |
| Personalny trening | Potwierdzenie trenera i okno niezgodności. | Pierwotny pomysł wymagający osobnego potwierdzenia klienta oraz reguły „6 godzin” nie jest opisem tej implementacji. |
| Eksport godzin | Osobny wybór miesiąca i pełne dane miesięczne do eksportu. | Własny okres i aktualne filtry widoku nie są eksportowane 1:1 tym samym formularzem. |
| Historia wejść mobile | Po redesignie #311 ekran wejść ma historię bez przyszłych rezerwacji i ograniczony zestaw filtrów. | Dawny przełącznik „Pokaż zarezerwowane” nie opisuje obecnego ekranu; arkusz konkretnego karnetu jest innym widokiem. |

Reguły liczenia raportów nie są jednakowe: frekwencja obejmuje już rozpoczęte nieodwołane zajęcia i jawnie wyróżnia nieoznaczone obecności, a godziny wymagają zakończonych terminów. Ich sum nie należy porównywać bez zrozumienia podstawy. [Dokładna semantyka](Reporting-and-settlements).

## Otwarte zmiany i zgłoszenia

| Pozycja | Co pozostaje do sprawdzenia lub wykonania |
| --- | --- |
| [#121 / PR #303](https://github.com/studioforyou/zpi-studio/pull/303) | Integracja z kalendarzem zewnętrznym nie jest częścią bazowego maina. Opis funkcji i review tego PR-a nie są dowodem wdrożenia. |
| [#282 / PR #312](https://github.com/studioforyou/zpi-studio/pull/312) | Przebudowa panelu webowego jest w toku. Nowe adresy i pulpit z tego PR-a nie są adresami opisywanej wersji. |
| [#238](https://github.com/studioforyou/zpi-studio/issues/238) | Apple Developer/APNs i weryfikacja rzeczywistych powiadomień iOS. |
| [#309](https://github.com/studioforyou/zpi-studio/issues/309) | Klient nie ma pełnego objaśnienia zasad odrabiania w ofercie karnetu przed zakupem. |
| [#256](https://github.com/studioforyou/zpi-studio/issues/256) | Pełna obsługa dodania/zmiany/usuwania zdjęcia profilowego. Awatar lub inicjały nie dowodzą kompletnego uploadu. |
| [#249](https://github.com/studioforyou/zpi-studio/issues/249), [#242](https://github.com/studioforyou/zpi-studio/issues/242) | Zgłoszenia dotyczące odświeżania danych podopiecznego i filtrowania jego rezerwacji. |
| [#259](https://github.com/studioforyou/zpi-studio/issues/259), [#260](https://github.com/studioforyou/zpi-studio/issues/260) | Stan odczytu i ostatnia aktywność w komunikacji wymagają odrębnego domknięcia zakresu. |
| [#279](https://github.com/studioforyou/zpi-studio/issues/279) | Spójność minimum uczestników między rodzajem usługi a instancją zajęć. |
| [#286](https://github.com/studioforyou/zpi-studio/issues/286) | Oznaczenie autora wiadomości dla wielu profili jednego konta. |
| [#251](https://github.com/studioforyou/zpi-studio/issues/251), [#252](https://github.com/studioforyou/zpi-studio/issues/252) | Ogólne usuwanie i zmiany czasów różnych rodzajów wydarzeń. Istniejące wyspecjalizowane akcje nie muszą realizować całego opisu tych zgłoszeń. |

Otwarte issue wskazuje potrzebę pracy, nie udowodnioną przyczynę błędu w każdej wersji. Również otwarte epiki i #41/#281 nie oznaczają braku całej implementacji: baza i redesign klienta mobilnego są już obecne. [Macierz wymagań](Requirements-traceability) zachowuje to rozróżnienie.

## Środowiska i integracje

- Terraform deklaruje obecnie **stage**. Nie ma kompletnego procesu promowania wydania do działającej produkcji.
- Automatyczne CD dotyczy backendu. Panel nie ma w repo kompletnego hostingu/CD, a mobile nie ma gotowego procesu wydania sklepowego. Android release korzysta z klucza debug.
- Stage zawiera dane testowe. Nie należy traktować tego środowiska jako docelowej instalacji dla prawdziwych danych klientów.
- Link aktywacji skonfigurowany w stage wskazuje lokalny panel `10.0.2.2:5173`. Przed przekazaniem zaproszeń zewnętrznym odbiorcom trzeba wskazać rzeczywisty host panelu.
- Wygaszanie ofert kolejki ma lokalny scheduler; przy Cloud Run skalowanym do zera i bez CPU pomiędzy żądaniami nie ma gwarancji przetwarzania co minutę. Operacje nad terminem również uzupełniają wygasłe oferty.
- Job Scheduler wykonuje części niezależnie i może zwrócić `200` mimo błędu jednej z nich. Wymaga analizy logów i wyników, nie tylko statusu HTTP.
- FCM jest kanałem dostawy, nie potwierdzeniem odczytania. Brak urządzenia, zgoda systemowa i preferencje wpływają na wynik.
- Backup Cloud SQL nie odtwarza sam treści plików GCS, tożsamości Firebase ani konfiguracji pozostałych usług. Usuwanie załączników wymaga uwzględnienia fizycznego storage.

Szczegóły eksploatacyjne i procedury naprawcze: [Infrastructure](Infrastructure), [Operations](Operations).

## Architektura i jakość

| Zagadnienie | Granica obecnej wiedzy lub implementacji |
| --- | --- |
| Własność tabel | Założenie publicznych kontraktów nie jest pełną izolacją SQL; są jawnie opisane odczyty między obszarami. |
| Test architektury | Kontroluje zależności klas i cykle, nie semantykę każdego zapytania SQL. |
| Model a produkt | M.in. `local_credential`, `payment_webhook_event`, `staff_rate` i część pól pozostają zapasem bez odpowiadającego przepływu. |
| Testy klientów | Test widgetu lub Vitest nie zastępuje testu na Androidzie/iOS, natywnych pluginów i prawdziwej integracji. |
| Wydajność | Nie ma tutaj raportu obciążenia, ustalonego SLA ani deklarowanego RTO/RPO dla całego systemu. |
| Bezpieczeństwo | Dokumentacja nie dowodzi testu penetracyjnego ani kompletnej polityki retencji i zgodności prawnej. |
| Dane demonstracyjne | Część seedów utrwala daty z pierwszego wykonania; nie odświeża całego grafiku przy każdym starcie. |
| Strefy czasu | Panel stosuje strefę studia; wiele mobilnych DTO wyświetla chwile przez `toLocal()` w strefie urządzenia. Test podróży między strefami wymaga osobnego sprawdzenia. |

## Proponowana kolejność dalszej pracy

1. **Domknięcie aktualnych integracji i regresji:** zweryfikować otwarte zgłoszenia na wspólnym commicie i przygotować stabilny przebieg demonstracyjny.
2. **Przekazanie wdrożenia:** hosting panelu, poprawne linki zaproszeń, podpisywanie i wydanie mobile, APNs oraz wspólny plan backupu i odtworzenia.
3. **Granice domeny i operacje w tle:** ograniczyć udokumentowane zależności SQL, ujednolicić niezawodne wyzwalanie zadań zależnych od czasu, obserwowalność jobów.
4. **Nowe integracje biznesowe:** rzeczywiste płatności, dalsza automatyzacja rozliczeń lub wielostudyjność po ustaleniu wymagań i testów.

Jest to rekomendacja wynikająca z audytu dokumentacyjnego, nie nowy zatwierdzony sprint. Priorytety produktu ustala zespół z odbiorcą.

## Źródła

Ograniczenia są powiązane z kodem i konfiguracją na stronach [Architecture](Architecture), [Mobile-application](Mobile-application), [Admin-application](Admin-application), [Reporting-and-settlements](Reporting-and-settlements), [Notifications](Notifications) i [Operations](Operations). Stan zadań pochodzi z [backlogu](https://github.com/studioforyou/zpi-studio/issues) na datę opracowania.
