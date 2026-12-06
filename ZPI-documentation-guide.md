# Dokumentacja w układzie ZPI

## Podstawa opracowania

Wiki stanowi wersjonowaną dokumentację projektu StudioForYou. Jej treść oparto na kodzie `main 22b98bc`, aktualnym backlogu oraz istniejących materiałach projektu. Zakres odpowiada [issue #176](https://github.com/studioforyou/zpi-studio/issues/176).

Sprawdzono publiczną [stronę ZPI na Wydziale Informatyki i Telekomunikacji PWr](https://wit.pwr.edu.pl/studenci/organizacja-toku-studiow/zpi), dostępny tam [szablon dokumentacji](https://wit.pwr.edu.pl/d/oGBUKOTtQKxVvAU1oREFBPF0WUXJ-VFtOSylDC0QHFm9PFQk5Eht1FRMSWHoFPFgHFkhCfn5aXlJfOA/zpi_szablon_dokumentacji-1.docx) i [kryteria oceny](https://wit.pwr.edu.pl/d/LGBUKOTtQKxVvAU1oREFBPF0WUXJ-VFtOSylDC0QHFm9PFQk5Eht1FRMSWHoFPFgHFkhCfn5aXFRYOA/zpi_-_kryteria_oceny25.xlsx), stan odczytu 6 grudnia 2026 r.

Szablon rozdziela cel i zakres, założenia, wymagania, projekt rozwiązania oraz wyniki/demonstrację; dopuszcza też m.in. słownik, skróty i opis implementacji. Kryteria akcentują kompletność, techniczną poprawność, uzasadnienia, spójność i czytelne źródła. Poniżej znajduje się mapa pokrycia tych obszarów w Wiki.

## Mapa rozdziałów

| Część układu dokumentacji | Odpowiednik w Wiki |
| --- | --- |
| Identyfikacja projektu i spis treści | [Home](Home), repozytorium i wersja bazowa. |
| 1. Symbole, oznaczenia, akronimy | [Glossary](Glossary). |
| 2. Cel i zakres | [Project-scope](Project-scope). |
| 3. Słownik pojęć | [Glossary](Glossary), [Domain-model-and-modules](Domain-model-and-modules). |
| 4. Stan wiedzy / kontekst rozwiązania — część opcjonalna | Opis problemu i wyborów w [Project-scope](Project-scope), [Architecture](Architecture), [ADR-Decisions](ADR-Decisions). Nie przypisujemy zespołowi niewykonanych badań konkurencji. |
| 5. Założenia wstępne | [Architecture](Architecture), [ADR-Decisions](ADR-Decisions), [Limitations-and-roadmap](Limitations-and-roadmap). |
| 6. Wymagania produktu | [Project-scope](Project-scope), [Requirements-traceability](Requirements-traceability). |
| 7. Projekt produktu | [Architecture](Architecture), [Backend-modules](Backend-modules), [Module-contracts](Module-contracts), [Database-model](Database-model), [Security](Security), [API-Convention](API-Convention). |
| 8. Implementacja — część opcjonalna | [Module-workflows](Module-workflows), [Notifications](Notifications), [Reporting-and-settlements](Reporting-and-settlements), opisy [mobile](Mobile-application) i [web](Admin-application). |
| 9. Wyniki / demonstracja produktu | [Demonstration](Demonstration), [Testing-and-quality](Testing-and-quality), [Limitations-and-roadmap](Limitations-and-roadmap). |

Instrukcje [uruchomienia](Local-development), [wdrożenia](Infrastructure), [CI/CD](CI-CD-process) i [utrzymania](Operations) uzupełniają projekt o informacje potrzebne osobie przejmującej system.

## Dokumentacja, raport i prezentacja

To różne materiały. Wiki opisuje system w głębi i służy jego utrzymaniu. Artykuł/raport na ZPI Day jest krótszym opracowaniem wyników, a poster i prezentacja służą przedstawieniu projektu.

W backlogu są osobne zadania: [fiszka #173](https://github.com/studioforyou/zpi-studio/issues/173), [poster #174](https://github.com/studioforyou/zpi-studio/issues/174), [prezentacja #175](https://github.com/studioforyou/zpi-studio/issues/175) i [raport LaTeX #280](https://github.com/studioforyou/zpi-studio/issues/280). Publikacja Wiki nie jest potwierdzeniem złożenia tych materiałów ani otrzymania oceny.

Publiczne instrukcje raportu nie są całkowicie zgodne w sprawie długości: strona wydziału podaje cztery strony, a [strona raportu ZPI Day](https://zpi-day.org/pl/docs/abstract) wskazuje sześć. Dla #280 ostateczny wariant i sposób oddania trzeba potwierdzić z opiekunem/organizatorami. Ta rozbieżność nie ogranicza technicznej zawartości niniejszej Wiki.

## Dane i potwierdzenia formalne

Tytuł roboczy systemu to **StudioForYou**. Autorstwo i przebieg realizacji są sprawdzalne w [repozytorium](https://github.com/studioforyou/zpi-studio), [pull requestach](https://github.com/studioforyou/zpi-studio/pulls?q=is%3Apr) i [backlogu](https://github.com/studioforyou/zpi-studio/issues). Nie zastępujemy nazwisk autorów danymi z przypadkowej konfiguracji Git, a nicków nie przedstawiamy jako oficjalnej metryki uczelnianej.

Do formalnego dokumentu oddawanego opiekunowi zespół dołącza potwierdzone dane autorów, opiekuna i afiliacji oraz wymagane oświadczenia. Metrykę należy uzupełnić na podstawie danych uczelnianych; repozytorium nie zawiera jej pełnej, zweryfikowanej wersji.

Również ukończenie tej dokumentacji nie oznacza automatycznie zaznaczenia kryterium „przejrzana przez zespół i złożona”. Jest to osobny krok odbioru z #176.

## Jak odtworzyć wynik i przygotować demonstrację

1. Zanotować commit, profil środowiska i datę danych testowych.
2. Uruchomić system według [Local-development](Local-development).
3. Zrealizować scenariusze z [Demonstration](Demonstration) i zapisać ich rzeczywiste wyniki.
4. Korzystać z [Testing-and-quality](Testing-and-quality), aby odróżnić testy automatyczne, smoke test, test urządzenia i kontrolę konfiguracji.
5. Ograniczenia i niedostarczone elementy przedstawić jawnie, korzystając z [Limitations-and-roadmap](Limitations-and-roadmap).

Nie należy podawać procentu pokrycia testami, efektywności biznesowej, SLA ani gotowości produkcyjnej bez pomiaru lub odpowiedniego dowodu.

## Źródła techniczne i bibliografia

- [Repozytorium wersji bazowej](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf) i linki do konkretnych źródeł na stronach Wiki.
- [Spring Boot](https://docs.spring.io/spring-boot/), [Spring Modulith](https://docs.spring.io/spring-modulith/reference/).
- [PostgreSQL](https://www.postgresql.org/docs/18/), [Flyway](https://documentation.red-gate.com/flyway).
- [Flutter](https://docs.flutter.dev/), [Riverpod](https://riverpod.dev/docs/introduction/getting_started), [React](https://react.dev/).
- [Firebase Authentication](https://firebase.google.com/docs/auth), [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging).
- [Cloud Run](https://cloud.google.com/run/docs), [Cloud SQL](https://cloud.google.com/sql/docs/postgres), [Terraform](https://developer.hashicorp.com/terraform/docs).
- [OpenAPI](https://spec.openapis.org/oas/v3.1.0), [Problem Details RFC 9457](https://www.rfc-editor.org/rfc/rfc9457).

Dokumentacje dostawców wyjaśniają użyte technologie. O tym, które ich możliwości faktycznie wykorzystuje StudioForYou, rozstrzyga podlinkowany kod projektu.
