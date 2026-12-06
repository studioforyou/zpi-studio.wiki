# Cel, zakres i wymagania

## Problem i cel

Studio prowadzące treningi grupowe i personalne potrzebuje wspólnej informacji o grafiku, zapisach, uprawnieniach klientów i pracy kadry. Sam kalendarz nie wystarcza: rezerwacja zależy od karnetu, wieku, dokumentów, zasad anulowania i dostępności sali. Zmiana prowadzącego lub odwołanie terminu musi pozostawać spójne z zapisami i komunikacją.

StudioForYou porządkuje te czynności w jednym systemie. Celem jest umożliwienie klientowi samodzielnej obsługi codziennych spraw oraz danie trenerowi i administratorowi informacji potrzebnej do pracy. Osiągnięcie tego celu można sprawdzić scenariuszami z [Demonstracji](Demonstration); dokumentacja nie przypisuje projektowi niezmierzonych oszczędności czasu ani efektów komercyjnych.

## Odbiorcy i granice

| Aktor | Potrzeby i dostęp |
| --- | --- |
| Klient | Oferta i karnety, rezerwacje, historia, odróbki, dokumenty i kontakt ze studiem. |
| Opiekun dziecka | Działa na swoim koncie w imieniu uprawnionych profili dzieci. Dziecko nie potrzebuje własnego loginu. |
| Trener | Własny grafik, podopieczni, potwierdzanie odbycia zajęć i obecności, dostępność, urlopy, zastępstwa i komunikacja. |
| Administrator studia | Konta i uprawnienia, oferta, grafik, grupy, karnety, spory, komunikacja, raporty i rozliczenia. |
| Administrator wielu studiów | Pierwotna potrzeba z backlogu; brak osobnego działającego panelu zarządzania wieloma studiami w opisanej wersji. |

Jedno konto może mieć kilka ról. Rola w interfejsie określa kontekst pracy, natomiast uprawnienia i dostęp do konkretnego profilu są weryfikowane na backendzie. [Bezpieczeństwo](Security) opisuje szczegóły tego rozdzielenia.

Model i konfiguracja dotyczą jednej instancji studia. Obecność tabeli `studio` nie oznacza wdrożonej izolacji wielu klientów SaaS. Uruchomienie produkcji, płatności operatora i rozliczenia podatkowe nie należą do gotowych możliwości tej wersji.

## Wymagania funkcjonalne i realizacja

| Obszar | Dostarczona możliwość | Powiązanie |
| --- | --- | --- |
| Konta i dostęp | Zaproszenie e-mail, aktywacja, logowanie i reset przez Firebase, role, uprawnienia, zawieszenie dostępu i historia zmian. | [#46–64 i #67](Requirements-traceability), [Security](Security) |
| Rodzina i profile | Obsługa własnego profilu i dzieci, wybór kontekstu działania, uprawnienia opiekuna i relacje z trenerami. | #49, #51, #55–61, #116 |
| Karnety i oferta | Produkty i warianty, przypisanie lub zakup testowy, ważność, saldo, historia wejść, korekty, przedłużenia i zawieszenia. | #69–85, [przepływy](Business-workflows) |
| Rezerwacje grupowe | Weryfikacja uprawnień, zapis i anulowanie, lista rezerwowa z przyznaniem miejsca lub terminem potwierdzenia. | #87–94, #106, #110 |
| Treningi personalne | Planowanie, pakiet, potwierdzenie przez trenera, odwołanie z podglądem konsekwencji, zgłoszenie niezgodności i decyzja administratora. | #76–79, #95, #98, #102, #105, #107, #113, #125 |
| Stałe grupy | Administracyjne zarządzanie członkami, powiązanie z serią i automatyczne zapisy zgodnie z regułami. | #109; mobilna zakładka grup trenera pozostaje ograniczona |
| Planowanie i kadra | Wydarzenia, serie i pojedyncze wyjątki, sale i ich współdzielenie, konsultacje bez konta gościa, dostępność i nieobecności, zastępstwa, historia terminu. | #104, #108, #111, #122–139 |
| Dokumenty i dane trenerskie | Przegląd i akceptacja wersji dokumentu, cofnięcie opcjonalnej zgody; karta podopiecznego i ograniczony dostęp do notatek zdrowotnych. | #50, #99; bez pełnego panelu publikacji dokumentów |
| Komunikacja | Rozmowy, załączniki, ogłoszenia, powiadomienia i ich historia; osobne preferencje PUSH/IN_APP dla ról. | #141–161, [Notifications](Notifications) |
| Raporty | Aktywność klientów, frekwencja i obłożenie, odwołania, sprzedaż, sale, godziny kadry i osoby nieaktywne. | #163–171 |
| Rozliczenia | Zapis miesięcznej podstawy, uzgodniona kwota, jawne korekty, częściowe wypłaty i eksport. | [#301](https://github.com/studioforyou/zpi-studio/issues/301), [raporty i rozliczenia](Reporting-and-settlements) |

Pełne powiązanie z historyjkami znajduje się w [macierzy wymagań](Requirements-traceability). Szczegóły reguł i wyjątków opisują [przepływy użytkowników](Business-workflows) i [procesy modułów](Module-workflows).

## MUST / SHOULD / LATER / IDEA

Issue [#20](https://github.com/studioforyou/zpi-studio/issues/20) przewidywało klasyfikację MoSCoW, jednak aktualny dostępny backlog nie zawiera kompletnego oznaczenia priorytetów dla historyjek. Dlatego poniższy podział **porządkuje zakres tej dokumentacji**; nie przedstawia nieudostępnionej, zatwierdzonej przez prowadzącego bazy priorytetów.

| Kategoria | Znaczenie w tym opracowaniu | Zakres |
| --- | --- | --- |
| MUST | Podstawa użytecznego systemu studia, obecna w opisanej wersji. | Konta i dostęp, uczestnicy i opiekunowie, oferta i karnety, planowanie terminu, rezerwacje i ich konsekwencje, podstawowa praca trenera i administratora, utrwalanie danych. |
| SHOULD | Dostarczone rozszerzenia codziennej obsługi. | Kolejki i odróbki, grupy stałe, zastępstwa urlopowe, historia zmian, komunikacja z załącznikami, preferencje powiadomień, raporty i ręczna ewidencja rozliczeń. |
| LATER | Konkretne niedostarczone lub wymagające domknięcia rozszerzenia. | Kalendarze zewnętrzne #121/#303, nowy panel webowy #282/#312, konfiguracja push iOS #238, panel administratora wielu studiów #65/#66/#305, braki i zgłoszenia z [rejestru ograniczeń](Limitations-and-roadmap). |
| IDEA | Możliwe dalsze kierunki, bez deklaracji wdrożenia lub zatwierdzenia produktu. | Rzeczywista bramka płatności, automatyczne naliczanie wynagrodzeń, integracja bankowa/księgowa, mierzone SLA i testy wydajności dla docelowego ruchu. |

Kategoria SHOULD nie znaczy „niewykonane”, a zamknięty ticket nie dowodzi realizacji całego pierwotnego opisu. Przykładowo #147 jest scalone, lecz nie czyni z aplikacji systemu e-mail/SMS; preferencje dotyczą PUSH i skrzynki w aplikacji.

## Wymagania jakościowe i sposób ich sprawdzenia

| Wymaganie | Zastosowane rozwiązanie | Dowód lub kontrola | Granica |
| --- | --- | --- | --- |
| Użytkownik działa tylko na dozwolonych danych | Weryfikacja JWT, statusu konta, ról, uprawnień i relacji do profilu. | [Security](Security), testy kontroli dostępu. | Widoczność przycisku w UI nie jest zabezpieczeniem. |
| Zapis nie rozjeżdża salda i grafiku | Transakcje, ograniczenia bazy, wersjonowanie oraz blokady w newralgicznych przepływach. | [Database-model](Database-model), [Module-workflows](Module-workflows). | Nie każda operacja ma ten sam mechanizm idempotencji. |
| Można prześledzić istotne zmiany | Audit, ledger karnetu, historia wydarzenia i zachowywana historia rewizji rozliczenia. | Osobne widoki historii i testy. | Brak deklaracji pełnego audytu każdego odczytu i każdej tabeli oraz niezmienności danych wobec administratora SQL. |
| Awaria powiadomienia nie cofa zapisu biznesowego | Obsługa po zatwierdzeniu transakcji, rejestr publikacji, historia dostaw i ponowienia. | [Notifications](Notifications). | FCM nie gwarantuje odczytu ani dokładnego czasu dostarczenia. |
| Projekt można odtworzyć | Migracje Flyway, wersjonowane zależności, Docker i Terraform. | [Local-development](Local-development), [CI-CD-process](CI-CD-process). | Sekrety i konta usług trzeba dostarczyć oddzielnie. |
| Kod ma sprawdzalne granice i regresje | Spring Modulith, testy backendu, Flutter i Vitest, analiza i formatowanie w CI. | [Testing-and-quality](Testing-and-quality). | Brak ustalonego tutaj progu pokrycia lub liczbowego SLA. |

## Ocena rezultatu

Wersja obejmuje kompletny przekrój aplikacji studia, od dostępu użytkownika do zapisów, pracy kadry i raportowania. Gotowość poszczególnych integracji jest różna: lokalne działanie API, poprawny build, test jednostkowy, poprawna konfiguracja chmury i rzeczywista dostawa powiadomienia na urządzenie są osobnymi dowodami.

Nie wyznaczamy procentu ukończenia projektu na podstawie liczby zamkniętych issue. Wymagałoby to zatwierdzonego planu i wag wymagań. [Scenariusze demonstracyjne](Demonstration) pozwalają ocenić działanie, a [ograniczenia](Limitations-and-roadmap) określają pozostałe granice.

## Źródła

- [Issue #176](https://github.com/studioforyou/zpi-studio/issues/176), [pierwotne przeniesienie wymagań #20](https://github.com/studioforyou/zpi-studio/issues/20), [backlog](https://github.com/studioforyou/zpi-studio/issues).
- [Wersja bazowa implementacji](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf).
- [Mobilny router](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/mobile/lib/app/router/app_router.dart), [panel webowy](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/web/src), [API backendu](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend).
