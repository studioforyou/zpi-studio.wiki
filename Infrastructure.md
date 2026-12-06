# Infrastruktura i środowiska

> Stan konfiguracji: `main` [`22b98bc`](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026. Opis deklaracji Terraform nie jest potwierdzeniem aktualnego stanu zasobów w konsoli GCP.

## Co obecnie istnieje w repozytorium

Dwa warianty pracy są skonfigurowane: lokalny `dev` i chmurowy `stage`. Aplikacje klienckie nazywają drugi wariant `staging`, a backend i Terraform `stage`. To nazwy tego samego przeznaczenia, nie dodatkowe środowiska.

| Element | Dev | Stage |
|---|---|---|
| Backend | Spring Boot na komputerze lub Compose | Cloud Run `zpi-backend-stage` |
| PostgreSQL | obraz `postgres:18-alpine`, `zpi_studio` | Cloud SQL PostgreSQL 18, baza `zpi` |
| Uwierzytelnianie | Firebase projektu dev | Firebase tego samego projektu GCP co backend stage |
| Dane przykładowe | profil `dev` włącza seed | profil `stage` również włącza seed |
| Pliki | lokalny katalog / wolumen | prywatny bucket GCS |
| E-mail / push | rekomendowane `LOG`; opcjonalnie Brevo/FCM | `BREVO` / `FCM` |
| Prace okresowe | lokalny scheduler zadania powiadomień | Cloud Scheduler wywołujący endpoint OIDC |
| Panel | lokalny Vite | konfiguracja klienta do stage; hosting nie jest dostarczony |
| Dystrybucja mobile | `flutter run` / lokalny build | brak automatycznego wydania sklepowego |

Katalogu `envs/prod` ani workflow publikującego panel lub aplikację do sklepów nie ma. Produkcyjny wariant jest możliwym rozszerzeniem modułu, nie wdrożonym środowiskiem.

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
    Actions["GitHub Actions"] -->|WIF / krótkotrwałe poświadczenia| Registry["Artifact Registry"]
    Registry -->|obraz oznaczony SHA| Run
```

Strzałka do panelu oznacza korzystanie z API, nie istniejący hosting frontendu na GCP. Przeglądarka panelu używa ścieżek względnych; hosting musi zapewnić reverse proxy `/api`.

## Zasoby Terraform i granice dostępu

Moduł `infrastructure/modules/app` jest współdzielonym stosem jednego środowiska; `envs/stage` przekazuje do niego parametry. Każde środowisko powinno mieć własny stan.

| Zasób | Konkretna konfiguracja |
|---|---|
| Sieć | VPC bez automatycznych podsieci, podsieć Cloud Run `10.10.0.0/24` dla stage, Private Service Access do Cloud SQL |
| Cloud SQL | PostgreSQL 18, `db-f1-micro`, `ZONAL`, prywatny adres, wymagane szyfrowane połączenia, automatyczny wzrost dysku |
| Odtwarzanie bazy | backupy włączone, PITR włączone, ochrona przed usunięciem domyślnie włączona |
| Cloud Run | region domyślnie `europe-central2`, minimum 0 i maksimum 2 instancje, port 8080, Direct VPC egress `PRIVATE_RANGES_ONLY` |
| Dostęp do usługi | `INGRESS_TRAFFIC_ALL`; przy `allow_public_ingress=true` rola invoker dla `allUsers`. Dostęp biznesowy nadal sprawdza Spring Security |
| Artefakty | repozytorium obrazów `zpi-studio`, obrazy backendu |
| Załączniki | bucket `<project_id>-files`, `STANDARD`, uniform bucket-level access, blokada publicznego dostępu |
| Sekrety | wygenerowane hasło DB i osobny sekret na klucz Brevo |
| Scheduler | zadanie `zpi-notifications-stage`, domyślnie co 5 minut, strefa `Europe/Warsaw`, deadline 180 s |
| Konto backendu | dostęp do konkretnych sekretów, Firebase Authentication Admin, nadawanie FCM, obiekty własnego bucketa |
| Konto CI/CD | zapis do jednego Artifact Registry, wdrażanie wskazanego Cloud Run i `act as` na koncie backendu |
| Konto schedulera | wywołanie Cloud Run; backend dodatkowo sprawdza token tego konkretnego konta |

Terraform nie ustawia jawnie budżetu CPU/RAM kontenera. Dockerfile uruchamia JVM z `-XX:MaxRAMPercentage=60`; procent odnosi się do faktycznego limitu kontenera. Nie należy traktować domyślnych wartości platformy jako przyjętego profilu wydajności lub potwierdzonego limitu użytkowników.

Bucket nie ma włączonego soft delete: `retention_duration_seconds=0`. Skasowanie pliku po usunięciu wiadomości nie jest odwracalne przez funkcję aplikacji. Pobieranie i autoryzacja odbywają się przez backend - klient nie dostaje publicznego ani podpisanego URL do obiektu.

## Sekrety i konfiguracja procesu

Backend dostaje połączenie JDBC przez prywatny adres z `sslmode=require`. Hasło DB i klucz Brevo pochodzą z Secret Manager, wersja `latest`. Firebase Admin SDK i klient GCS używają na Cloud Run poświadczeń przypisanego konta serwisowego; nie trzeba montować pliku klucza.

Hasło DB powstaje w Terraform i jego wartość znajduje się również w stanie. Klucz Brevo jest dodawany poza Terraform: moduł tworzy sam sekret, aby wartość klucza nie trafiła do stanu.

| Zmienna | Znaczenie |
|---|---|
| `SPRING_PROFILES_ACTIVE` | `stage` |
| `SPRING_DATASOURCE_*` | adres, użytkownik i hasło bazy |
| `FIREBASE_PROJECT_ID` | projekt akceptowanych tokenów użytkowników oraz Admin SDK |
| `MAIL_PROVIDER / MAIL_FROM / BREVO_API_KEY` | rzeczywista wysyłka zaproszeń |
| `PUSH_PROVIDER` | `FCM` |
| `FILE_STORAGE_PROVIDER / FILE_STORAGE_BUCKET` | `GCS` i prywatny bucket |
| `INVITATION_LINK_BASE_URL` | adres strony akceptacji zaproszenia |
| `JOBS_OIDC_AUDIENCE / JOBS_OIDC_SERVICE_ACCOUNT` | oczekiwany odbiorca i konto tokenu schedulera |

Aktualny `envs/stage/main.tf` ustawia stronę zaproszenia na `http://10.0.2.2:5173/invite`, czyli lokalny panel widziany z emulatora. Nie jest to docelowy adres dla użytkowników spoza stanowiska dewelopera. Publikacja panelu wymaga zmiany tego ustawienia.

## Zadania okresowe

Cloud Scheduler wysyła `POST /internal/jobs/notifications/run` z Google OIDC. Spring wymaga właściwego wystawcy, audience, e-maila konta serwisowego oraz `email_verified=true`. Token użytkownika Firebase nie zastępuje tego tokenu. Gdy oczekiwane audience lub konto nie są ustawione, endpoint odrzuca żądania.

`NotificationJobs` kolejno wykonuje automatyczne odwoływanie zbyt mało obsadzonych zajęć, automatyczne zapisy stałych grup, przypomnienia o zajęciach i karnetach, powiadomienia o otwarciu zapisów, ponowienia dostarczeń oraz obsługę niedokończonych zdarzeń. Części są izolowane: błąd jednej jest zapisywany w logu, a kolejne nadal działają.

Osobny `WaitlistOfferExpiry` ma w aplikacji timer co minutę. Cloud Run z minimum 0 instancji i CPU zależnym od obsługi żądań nie zapewnia ciągłej pracy tego timera. Operacje na zajęciach również rozliczają wygasłe oferty. Terminowego działania w zupełnie nieaktywnym studiu nie należy utożsamiać z gwarantowanym minutowym SLA. Szczegóły: [Utrzymanie](Operations) i [Ograniczenia](Limitations-and-roadmap).

## Pierwsze przygotowanie stage

Wymagane są Terraform `>=1.16`, Google Cloud CLI, projekt z billingiem, Firebase skonfigurowany dla tego projektu i uprawnienia do tworzenia zasobów. Plik blokady wersji providerów należy zachować; deklaracje używają `hashicorp/google ~>8.7` i `hashicorp/random ~>3.9`.

Stan używa backendu GCS `studioforyou-tfstate-stage` z prefiksem `stage`. Ten bucket stanu jest założeniem inicjalizacji, a nie zasobem tworzonym przez moduł aplikacji. Dostęp do niego wymaga osobnego przygotowania.

Z `infrastructure/envs/stage/`:

```sh
gcloud auth login
gcloud auth application-default login
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan
```

W `terraform.tfvars` trzeba uzupełnić `project_id` i zweryfikowany w Brevo `mail_from`. Na Windows kopiowanie pliku można wykonać przez `Copy-Item`.

Pierwsza rewizja Cloud Run wymaga istniejącej wersji sekretu Brevo. Przy pierwszym uruchomieniu przygotowuje się sam sekret, dodaje wartość bez umieszczania jej w historii poleceń, a dopiero następnie stosuje pełny plan. Repozytorium opisuje bootstrap z `terraform apply -target=module.app.google_secret_manager_secret.brevo_api_key`; targeted apply jest wyjątkiem tej zależności startowej, nie codziennym sposobem wdrażania.

`terraform apply` tworzy infrastrukturę i początkowy obraz demonstracyjny Cloud Run. Właściwy obraz aplikacji wdraża Backend CD. Moduł ignoruje późniejsze zmiany obrazu i etykiet rewizji, aby kolejne `apply` nie cofnęło wdrożenia.

Po przygotowaniu odczytaj `terraform output` i skonfiguruj środowisko GitHub `stage` zgodnie z [CI/CD](CI-CD-process). Dokumentacja nie oznacza, że te operacje zostały wykonane podczas jej opracowania.

## Źródła

- [Moduł infrastruktury](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app), [parametry stage](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/envs/stage/main.tf).
- [Sieć](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/network.tf), [baza](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/database.tf), [Cloud Run](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/cloud_run.tf).
- [Tożsamości i WIF](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/iam.tf), [sekrety](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/secrets.tf), [GCS](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/storage.tf).
- [Scheduler](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/scheduler.tf), [zadanie aplikacji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/java/studioforyou/pl/backend/communication/jobs/NotificationJobs.java).
