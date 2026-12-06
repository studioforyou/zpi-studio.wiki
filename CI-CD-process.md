# CI/CD i sposób wydawania zmian

> Stan: `main` [`22b98bc`](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026.

Repozytorium ma cztery workflow GitHub Actions. Trzy weryfikują PR-y, jeden publikuje backend na stage. Testowanie, zbudowanie artefaktu i wdrożenie są oddzielnymi czynnościami.

## Rzeczywiste bramki CI

| Workflow | Kiedy się uruchamia | Kroki | Czego nie robi |
|---|---|---|---|
| Backend CI | PR zmieniający `backend/**` albo sam `backend-ci.yml` | Sprawdzenie numeracji migracji/seedów względem gałęzi bazowej; Temurin 21; `./mvnw -B verify` z Testcontainers; sprawdzenie `docker build` | Nie wdraża backendu |
| Mobile CI | PR do `main` ze zmianą `mobile/**` albo `mobile-ci.yml` | Flutter 3.47.7; `flutter pub get`; kontrola formatu; `flutter analyze`; `flutter test` | Nie buduje APK/AAB/IPA i nie publikuje w sklepach |
| Web CI | PR do `main` ze zmianą `web/**` albo `web-ci.yml` | Node z `web/.nvmrc`; `npm ci`; Prettier; oxlint; TypeScript; Vitest; bundle Vite staging | Nie hostuje panelu i nie wysyła bundla |
| Backend CD | push na `main` ze zmianą `backend/**` albo `backend-cd.yml` | WIF; budowanie obrazu; push do Artifact Registry; nowa rewizja Cloud Run stage | Nie wdraża Terraform ani osobnego środowiska prod |

Każdy workflow CI anuluje wcześniejszy przebieg tego samego PR-a po nowszym pushu. Backend CD ma jedną grupę współbieżności i `cancel-in-progress: false`, więc nie przerywa bieżącego wdrożenia kolejnym pushem.

Filtry ścieżek mają znaczenie: zmiana tylko głównego Compose, skryptów, dokumentacji lub Terraform nie jest automatycznie pełnym uruchomieniem wszystkich kontroli. W tym commicie nie ma osobnego workflow Terraform, skanowania bezpieczeństwa, testów wydajności ani harmonogramu nocnych testów E2E. Takie kontrole trzeba dobrać do zmiany i wykonać osobno.

## Od zadania do scalonej zmiany

Zespół pracuje na chronionym `main` i krótkich gałęziach zadaniowych. Zgodnie z [workflow zespołu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/WORKFLOW.md) PR powinien mieć spełniony zakres, odpowiednie kontrole i co najmniej jedno zatwierdzające review, a scalanie odbywa się przez squash. Format nazw określają [konwencje](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/NAMING_CONVENTIONS.md).

Same pliki workflow nie ustawiają ochrony gałęzi, obowiązkowych reviewerów ani wymaganych checks. Ich wymuszenie należy sprawdzić w konfiguracji GitHub; deklaracja DoD nie jest dowodem ustawienia reguły platformy.

```mermaid
flowchart LR
    Issue["Issue i kryteria akceptacji"] --> Branch["Gałąź z aktualnego maina"]
    Branch --> PR["Pull request"]
    PR --> CI["Kontrole właściwe dla zmiany"]
    PR --> Review["Review zespołu"]
    CI --> Merge["Squash do main"]
    Review --> Merge
    Merge --> Backend{"Zmiana backendu?"}
    Backend -->|tak| Deploy["Backend CD → stage"]
    Backend -->|nie| NoDeploy["Brak automatycznej publikacji klientów"]
    Deploy --> Acceptance["Sprawdzenie integracji na stage"]
```

Dockerfile backendu wykonuje pakowanie z `-DskipTests`. To poprawia czas budowy obrazu, ale oznacza, że sam sukces `docker build` nie zastępuje testów Maven; w Backend CI te testy są osobnym, wcześniejszym krokiem.

## Jak działa Backend CD

1. Checkout commita na `main`.
2. Pobranie krótkotrwałych poświadczeń Google przez Workload Identity Federation.
3. Konfiguracja Docker dla `<region>-docker.pkg.dev`.
4. Budowa obrazu `<region>-docker.pkg.dev/<project_id>/zpi-studio/backend:<github.sha>` i dodatkowego tagu `latest`.
5. Wysłanie tagów do Artifact Registry.
6. Wdrożenie obrazu z konkretnym SHA do `zpi-backend-<GCP_ENV>`.
7. Uruchomienie aplikacji w nowej rewizji, w tym migracji Flyway.

`latest` jest etykietą pomocniczą. Do identyfikacji wdrożenia, diagnozy i powrotu do wcześniejszego obrazu należy używać SHA lub nazwy rewizji.

CD nie wykonuje samodzielnie całego zestawu testów przed deployem. Oczekuje, że poprawność została sprawdzona przed scaleniem. Nie ma w nim dodatkowego automatycznego testu scenariuszy biznesowych po wdrożeniu; wykonuje go zespół zgodnie z [planem testów](Testing-and-quality).

## Konfiguracja GitHub i GCP

Workflow używa środowiska GitHub `stage`. Wymaga pięciu zmiennych:

| Zmienna GitHub | Wartość / pochodzenie |
|---|---|
| `GCP_PROJECT_ID` | projekt GCP dla stage |
| `GCP_REGION` | region środowiska, domyślnie `europe-central2` w Terraform |
| `GCP_ENV` | `stage` |
| `GCP_SERVICE_ACCOUNT` | e-mail konta CI/CD, output `cicd_service_account` |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | pełna nazwa providera WIF, output `github_workload_identity_provider` |

Terraform tworzy pulę i provider WIF, konto CI/CD i jego uprawnienia. Provider akceptuje tylko wskazane repozytorium oraz `refs/heads/main`. GitHub musi mieć `id-token: write`; CD ma to uprawnienie. Nie jest potrzebny długowieczny plik klucza konta CI w sekretach GitHub.

Konto CI może publikować obrazy do wskazanego Artifact Registry, wdrażać konkretną usługę Cloud Run i działać jako przypisane jej konto backendu. Konto aplikacji ma odrębne uprawnienia do bazy, Firebase, sekretów i załączników. [Infrastruktura](Infrastructure) opisuje ten podział.

## Co aktualizuje Terraform, a co workflow

| Obszar | Właściciel konfiguracji |
|---|---|
| Sieć, Cloud SQL, konta IAM, sekrety, bucket, Scheduler | Terraform |
| Środowisko, połączenia i podstawowy szkielet Cloud Run | Terraform |
| Obraz nowej rewizji backendu | Backend CD |
| Kod aplikacji i migracje | Repozytorium aplikacji |
| Zmienne środowiska GitHub `stage` | Konfiguracja GitHub utrzymywana przez zespół |
| Wartość klucza Brevo | Secret Manager, dodawana poza stanem Terraform |
| Hosting panelu i dystrybucja sklepowa mobile | Nie są jeszcze objęte workflow tego commita |

Terraform ignoruje zmiany obrazu, etykiet rewizji oraz pól klienta dopisywanych przez mechanizm wdrożenia. Dzięki temu zwykłe `terraform apply` nie powinno przywrócić początkowego obrazu demonstracyjnego.

## Wdrożenie i powrót do wcześniejszej wersji

Przed scaleniem migracji sprawdź jej zgodność z poprzednią aplikacją. Flyway nie cofa schematu po zmianie ruchu na starszą rewizję Cloud Run.

Jeśli nowa rewizja działa źle:

1. Ustal SHA, nazwę nowej i ostatniej poprawnej rewizji, błąd oraz wpływ na użytkowników.
2. Sprawdź, czy stary kod może pracować na aktualnym schemacie i danych.
3. Po decyzji osoby utrzymującej środowisko skieruj ruch na wskazaną poprawną rewizję; komenda i kontrola są w [runbooku](Operations).
4. Potwierdź healthcheck, logowanie i scenariusz, który zawiódł.
5. Przygotuj naprawę w repozytorium; sam routing ruchu nie zmienia gałęzi `main` ani SQL bazy.

Repozytorium nie dostarcza automatycznego rollbacku migracji, odtwarzania bazy ani procesu wydania produkcyjnego. Takiego kroku nie należy opisywać jako wykonującego się po każdym błędzie pipeline.

## Źródła

- [Backend CI](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.github/workflows/backend-ci.yml), [Backend CD](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.github/workflows/backend-cd.yml).
- [Mobile CI](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.github/workflows/mobile-ci.yml), [Web CI](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.github/workflows/web-ci.yml).
- [Dockerfile](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/Dockerfile), [IAM / WIF](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/iam.tf).
- [Definicja ukończenia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/DoD.md), [przebiegi Actions](https://github.com/studioforyou/zpi-studio/actions).
