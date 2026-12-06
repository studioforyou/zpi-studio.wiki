# CI/CD

Trzy workflow sprawdzają pull requesty, a Backend CD wdraża backend na stage. Konfiguracja jest w `.github/workflows/`.

## Kontrole pull requestów

| Workflow | Wyzwalacz | Kontrole |
|---|---|---|
| Backend CI | PR zmieniający `backend/**` albo `backend-ci.yml` | Numeracja migracji i seedów; Temurin 21; `./mvnw -B verify` z Testcontainers; `docker build` |
| Mobile CI | PR do `main` zmieniający `mobile/**` albo `mobile-ci.yml` | Flutter 3.47.7; zależności; format; `flutter analyze`; `flutter test` |
| Web CI | PR do `main` zmieniający `web/**` albo `web-ci.yml` | Node z `.nvmrc`; `npm ci`; Prettier; oxlint; TypeScript; Vitest; bundle staging |

CI anuluje wcześniejszy przebieg tego samego PR-a po nowszym pushu. Filtry ścieżek dobierają właściwy zestaw kontroli. Dla zmian Compose, Terraform lub skryptów uruchom dodatkowo kontrole opisane w [strategii testów](Testing-and-quality).

Mobile CI sprawdza kod Dart i widgety. Zmiany natywne wymagają także buildu Androida lub iOS. Web CI tworzy bundle; publikację panelu wykonuje się osobno.

## Przebieg zmiany

1. Utwórz gałąź z aktualnego `main` dla przypisanego issue.
2. Przygotuj implementację, testy i dokumentację.
3. Otwórz PR do `main` i poczekaj na właściwe kontrole.
4. Uzyskaj review co najmniej jednej osoby z zespołu.
5. Scal przez squash.
6. Sprawdź zmianę na stage.

Nazwy gałęzi, commitów i PR-ów określają [konwencje](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/NAMING_CONVENTIONS.md) i [workflow zespołu](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/WORKFLOW.md).

```mermaid
flowchart LR
    Issue["Issue"] --> Branch["Gałąź z main"]
    Branch --> PR["Pull request"]
    PR --> CI["Kontrole"]
    PR --> Review["Review"]
    CI --> Merge["Squash do main"]
    Review --> Merge
    Merge --> Backend{"Zmiana backendu?"}
    Backend -->|Tak| Build["Backend CD"]
    Backend -->|Nie| Acceptance
    Build --> Stage["Cloud Run stage"]
    Stage --> Acceptance["Sprawdzenie integracji"]
```

Backend CD uruchamia się dla zmian backendu. Dockerfile pakuje aplikację z `-DskipTests`; testy wykonuje wcześniej Backend CI w kroku Maven `verify`.

## Publikacja backendu

Push na `main` zmieniający `backend/**` albo `backend-cd.yml` uruchamia:

1. Checkout commita.
2. Uwierzytelnienie Google przez Workload Identity Federation.
3. Konfigurację Docker dla Artifact Registry.
4. Budowę obrazu oznaczonego SHA commita i tagiem `latest`.
5. Wysłanie obrazu.
6. Wdrożenie nowej rewizji `zpi-backend-<GCP_ENV>` na Cloud Run.
7. Start aplikacji i wykonanie migracji Flyway.

Nazwa obrazu:

```text
<region>-docker.pkg.dev/<project_id>/zpi-studio/backend:<github.sha>
```

Do diagnozy i powrotu do wcześniejszej wersji używaj SHA lub nazwy rewizji. Backend CD ma `cancel-in-progress: false` i nie przerywa bieżącego wdrożenia kolejnym pushem.

## Konfiguracja GitHub

Workflow używa środowiska `stage` z pięcioma zmiennymi:

| Zmienna | Wartość |
|---|---|
| `GCP_PROJECT_ID` | Projekt GCP stage |
| `GCP_REGION` | Region, domyślnie `europe-central2` |
| `GCP_ENV` | `stage` |
| `GCP_SERVICE_ACCOUNT` | Output Terraform `cicd_service_account` |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | Output Terraform `github_workload_identity_provider` |

Terraform tworzy provider WIF akceptujący wskazane repozytorium i `refs/heads/main`, konto CI oraz wymagane role. Workflow pobiera krótkotrwałe poświadczenia przez `id-token: write`.

## Podział konfiguracji

| Element | Zarządzanie |
|---|---|
| Sieć, Cloud SQL, IAM, bucket, sekrety i Scheduler | Terraform |
| Ustawienia środowiska i szkielet Cloud Run | Terraform |
| Obraz nowej rewizji | Backend CD |
| Kod i migracje | Repozytorium aplikacji |
| Zmienne GitHub `stage` | Konfiguracja GitHub |
| Wartość klucza Brevo | Secret Manager |

Terraform ignoruje zmiany obrazu i etykiet wprowadzane przy wdrożeniu, więc kolejne `apply` zachowuje obraz opublikowany przez CD.

## Kontrola wdrożenia i rollback

Po wdrożeniu sprawdź healthcheck, logowanie i zmieniony scenariusz biznesowy. Jeżeli trzeba wrócić do wcześniejszej rewizji:

1. Ustal ostatnią poprawną rewizję.
2. Sprawdź zgodność starej aplikacji z obecnym schematem i danymi.
3. Skieruj ruch na wybraną rewizję.
4. Sprawdź proces, który powodował błąd.

Flyway pozostawia wykonane migracje także po zmianie ruchu na starszy obraz. Komendy i procedurę odtwarzania opisuje [runbook](Operations).

## Źródła

- [Backend CI](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.github/workflows/backend-ci.yml), [Backend CD](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.github/workflows/backend-cd.yml).
- [Mobile CI](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.github/workflows/mobile-ci.yml), [Web CI](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/.github/workflows/web-ci.yml).
- [Dockerfile](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/Dockerfile), [IAM / WIF](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/iam.tf).
- [Definicja ukończenia](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docs/DoD.md), [przebiegi Actions](https://github.com/studioforyou/zpi-studio/actions).
