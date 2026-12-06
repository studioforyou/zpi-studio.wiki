# Infrastruktura

System ma lokalne środowisko `dev` oraz chmurowe `stage`. Klienci nazywają wariant chmurowy `staging`; backend i Terraform używają nazwy `stage`.

## Środowiska

| Element | Dev | Stage |
|---|---|---|
| Backend | Spring Boot w IDE lub Compose | Cloud Run `zpi-backend-stage` |
| Baza | PostgreSQL 18 w Compose, `zpi_studio` | Cloud SQL PostgreSQL 18, baza `zpi` |
| Logowanie | Firebase projektu dev | Firebase projektu GCP dla stage |
| Dane przykładowe | Profil `dev` włącza seed | Profil `stage` włącza seed |
| Pliki | Katalog / wolumen | Prywatny bucket GCS |
| E-mail / push | `LOG` albo Brevo/FCM | `BREVO` / `FCM` |
| Zadania okresowe | Scheduler w aplikacji | Cloud Scheduler |
| Panel | Lokalny Vite | Vite z konfiguracją i proxy stage |

Terraform jest podzielony na moduł `infrastructure/modules/app` i wywołujący go katalog `envs/stage`.

## Topologia

```mermaid
flowchart LR
    Client["Mobile / panel administratora"] -->|HTTPS i Firebase ID token| Run["Cloud Run: backend"]
    Client -->|logowanie| Auth["Firebase Authentication"]
    Run -->|JWT: klucze publiczne| Auth
    Run -->|Direct VPC egress| VPC["Prywatna VPC / podsieć"]
    VPC -->|JDBC TLS| DB["Cloud SQL PostgreSQL 18"]
    Run --> Files["Prywatny bucket załączników"]
    Run --> Secrets["Secret Manager"]
    Run --> Mail["Brevo"]
    Run --> Push["Firebase Cloud Messaging"]
    Scheduler["Cloud Scheduler"] -->|OIDC: konto schedulera| Run
    Actions["GitHub Actions"] -->|WIF| Registry["Artifact Registry"]
    Registry -->|obraz oznaczony SHA| Run
```

Panel wysyła żądania na ścieżki względne. Jego hosting wymaga przekazywania `/api` do backendu pod tym samym origin. Dostarczona konfiguracja uruchamia panel lokalnie.

## Zasoby

| Zasób | Konfiguracja |
|---|---|
| Sieć | VPC, podsieć Cloud Run `10.10.0.0/24` dla stage, Private Service Access do Cloud SQL |
| Cloud SQL | PostgreSQL 18, `db-f1-micro`, `ZONAL`, prywatny adres, szyfrowane połączenia, automatyczny wzrost dysku |
| Kopie bazy | Backup i PITR włączone; ochrona przed usunięciem instancji |
| Cloud Run | Domyślny region `europe-central2`, od 0 do 2 instancji, port 8080, Direct VPC egress `PRIVATE_RANGES_ONLY` |
| Dostęp HTTP | `INGRESS_TRAFFIC_ALL`; `allow_public_ingress=true` nadaje invoker `allUsers`; autoryzację zasobów wykonuje backend |
| Obrazy | Artifact Registry `zpi-studio` |
| Załączniki | Bucket `<project_id>-files`, `STANDARD`, uniform bucket-level access i blokada dostępu publicznego |
| Sekrety | Hasło bazy i klucz Brevo |
| Scheduler | `zpi-notifications-stage`, co 5 minut, `Europe/Warsaw`, deadline 180 s |

JVM korzysta z `-XX:MaxRAMPercentage=60`. CPU i RAM kontenera dobiera się do obciążenia w konfiguracji usługi; moduł Terraform nie ustawia ich jawnie.

## Konta serwisowe

| Konto | Dostęp |
|---|---|
| Backend | Odczyt konkretnych sekretów, Firebase Authentication Admin, wysyłanie FCM i obiekty własnego bucketa |
| CI/CD | Zapis obrazów w jednym Artifact Registry, wdrażanie wskazanego Cloud Run i `act as` na koncie backendu |
| Scheduler | Wywołanie Cloud Run; endpoint dodatkowo sprawdza token tego konta |

Backend łączy się z Cloud SQL przez JDBC z hasłem, po sieci prywatnej i z `sslmode=require`. W Cloud Run Firebase Admin SDK i GCS korzystają z poświadczeń przypisanego konta serwisowego.

Hasło bazy jest generowane przez Terraform, przechowywane w Secret Manager oraz w chronionym stanie Terraform. Wartość klucza Brevo dodaje się bezpośrednio do Secret Manager.

## Konfiguracja aplikacji

| Zmienna | Znaczenie |
|---|---|
| `SPRING_PROFILES_ACTIVE` | `stage` |
| `SPRING_DATASOURCE_*` | Połączenie z bazą |
| `FIREBASE_PROJECT_ID` | Projekt akceptowanych tokenów i Admin SDK |
| `MAIL_PROVIDER / MAIL_FROM / BREVO_API_KEY` | Wysyłka zaproszeń |
| `PUSH_PROVIDER` | `FCM` |
| `FILE_STORAGE_PROVIDER / FILE_STORAGE_BUCKET` | `GCS` i nazwa bucketa |
| `INVITATION_LINK_BASE_URL` | Strona przyjęcia zaproszenia |
| `JOBS_OIDC_AUDIENCE / JOBS_OIDC_SERVICE_ACCOUNT` | Audience i konto tokenu schedulera |

Sekrety bazy i Brevo są pobierane z wersji `latest`. Stage kieruje linki zaproszeń na `http://10.0.2.2:5173/invite`, czyli lokalny panel widziany z emulatora. Przy publikacji panelu trzeba ustawić jego adres w `INVITATION_LINK_BASE_URL`.

Załączniki pobiera się przez API wiadomości. Bucket ma wyłączone soft delete; po usunięciu wiadomości zawartość jest fizycznie kasowana. Zasady kopii i odtwarzania opisuje [runbook](Operations).

## Zadania okresowe

Cloud Scheduler wysyła `POST /internal/jobs/notifications/run` z Google OIDC. Backend sprawdza issuer, audience oraz zweryfikowany e-mail konta schedulera.

Job wykonuje automatyczne odwołania, zapisy stałych grup, przypomnienia i ponowienia dostarczeń. Przebieg oraz diagnostykę opisują [Powiadomienia](Notifications) i [Utrzymanie](Operations).

Osobny timer wygasza oferty kolejki wewnątrz aplikacji. Przy skalowaniu Cloud Run do zera przetwarzanie wygasłych ofert jest również wykonywane przy kolejnych operacjach nad zajęciami.

## Przygotowanie stage

Wymagane są Terraform `>=1.16`, Google Cloud CLI, projekt z billingiem, Firebase oraz uprawnienia do tworzenia zasobów. Providery mają zakresy `google ~>8.7` i `random ~>3.9`; plik blokady wersji przechowujemy w repozytorium.

Stan używa bucketa GCS `studioforyou-tfstate-stage` i prefiksu `stage`. Bucket stanu oraz dostęp do niego przygotowuje administrator środowiska.

Z `infrastructure/envs/stage/`:

```sh
gcloud auth login
gcloud auth application-default login
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan
```

W PowerShell zamiast `cp` można użyć `Copy-Item`. Uzupełnij `project_id` i zweryfikowany w Brevo `mail_from`.

Przy pierwszym wdrożeniu:

1. Utwórz sekret Brevo: `terraform apply -target=module.app.google_secret_manager_secret.brevo_api_key`.
2. Dodaj wartość klucza do Secret Manager bez zapisywania jej w historii poleceń.
3. Zastosuj pełny plan przez `terraform apply`.
4. Odczytaj `terraform output` i skonfiguruj środowisko GitHub `stage` według [CI/CD](CI-CD-process).
5. Wdróż obraz aplikacji przez Backend CD i sprawdź healthcheck.

Terraform początkowo ustawia obraz demonstracyjny Cloud Run. Późniejsze obrazy i etykiety rewizji są zarządzane przez CD i pomijane przez `ignore_changes`.

## Źródła

- [Moduł infrastruktury](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app), [parametry stage](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/envs/stage/main.tf).
- [Sieć](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/network.tf), [baza](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/database.tf), [Cloud Run](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/cloud_run.tf).
- [Tożsamości i WIF](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/iam.tf), [sekrety](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/secrets.tf), [GCS](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/storage.tf).
- [Scheduler](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/scheduler.tf), [zadanie aplikacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/jobs/NotificationJobs.java).
