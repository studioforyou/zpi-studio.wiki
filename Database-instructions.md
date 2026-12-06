# Baza danych i migracje

Strukturę danych opisuje [model bazy](Database-model), a odpowiedzialność za tabele [mapa modułów](Backend-modules).

## Połączenia

| Klient | Host i port | Baza / użytkownik |
|---|---|---|
| Program na komputerze | `localhost:5432` | `zpi_studio` / `LOCAL_DB_USER` |
| Backend w Compose | `postgres:5432` | `zpi_studio` / `LOCAL_DB_USER` |
| Backend w IDE | `localhost:5432` | Baza wskazana w `SPRING_DATASOURCE_URL` |
| Backend stage | Prywatny adres Cloud SQL, port 5432 | `zpi` / `zpi_app` |

Lokalne hasło pochodzi z `LOCAL_DB_PASSWORD`. Stage pobiera je z Secret Manager i używa JDBC z `sslmode=require`. PostgreSQL 18 działa zarówno w Compose, jak i w Cloud SQL. Testcontainers tworzy oddzielny PostgreSQL dla testów.

Cloud SQL ma wyłącznie adres prywatny. Dostęp administracyjny z laptopa wymaga połączenia z odpowiednią siecią i uprawnień do środowiska.

## Dane lokalne

Compose zapisuje dane PostgreSQL w wolumenie `postgres_data`, montowanym do `/var/lib/postgresql`. Załączniki są w osobnym wolumenie `backend_files`.

Zmienne `POSTGRES_*` inicjalizują nowy katalog danych. Po zmianie hasła w `.env` istniejący użytkownik PostgreSQL zachowuje swoje hasło. Aktualizację połączeń i hasła przeprowadza się jako osobną operację.

## Migracje Flyway

Flyway wykonuje SQL przy starcie backendu. JPA działa z `ddl-auto=validate`: sprawdza schemat utworzony przez migracje.

| Element | Rola |
|---|---|
| `db/migration/V<liczba>__<opis>.sql` | Kolejne zmiany schematu, ograniczeń i danych słownikowych |
| `db/seed/R__seed_<NN>_<opis>.sql` | Powtarzalne migracje z danymi testowymi |
| `flyway_schema_history` | Kolejność wykonania, wersje i sumy kontrolne |
| Profil `seed` | Dodaje `db/seed` do lokalizacji Flyway |
| Profile `dev` i `stage` | Automatycznie włączają profil `seed` |

Model bazowy utworzono w `V2`; kolejne migracje rozwijają go o nowe pola i tabele. Błąd migracji zatrzymuje start API.

### Dodanie zmiany schematu

1. Pobierz aktualny `main` i sprawdź numery plików dodawanych równolegle.
2. Dodaj kolejny wolny numer migracji. Zastosowane migracje wersjonowane pozostaw bez zmian.
3. Przygotuj zmianę dla istniejących danych: wartości domyślne, uzupełnienie wierszy, ograniczenia i obsługę `NULL`.
4. Sprawdź migrację na pustej bazie oraz aktualizację poprzedniej wersji.
5. Uruchom kontrolę numeracji i testy obszaru.
6. Uzupełnij model bazy, mapę właścicieli i opis wpływu migracji w PR-ze.

```sh
git fetch origin main
python scripts/check_db_numbering.py --base origin/main
```

Skrypt sprawdza nazwy, unikalność numerów i ciągłość numeracji nowych plików względem gałęzi bazowej. Seedy używają dwucyfrowego numeru. Historyczne luki numerów pozostają częścią istniejącej historii.

## Dane testowe

Flyway uruchamia seedy po migracjach wersjonowanych. Powtarza plik, gdy zmieni się jego suma kontrolna. Seed powinien rozpoznawać własne przykłady, unikać duplikatów i zachowywać zmiany wykonane przez testera.

Zestawy danych obejmują:

| Obszar | Przykłady |
|---|---|
| Konta i oferta | Role, różne statusy kont, opiekunowie, dzieci, trenerzy, usługi i karnety |
| Grafik | Nakładające się terminy, sale, rezerwacje, kolejka i stałe grupy |
| Treningi personalne | Pakiety, potwierdzenia, odwołania, odróbki i niezgodności |
| Organizacja pracy | Dostępność, nieobecności, zastępstwa, konsultacje i historia wydarzeń |
| Komunikacja | Rozmowy, ogłoszenia, szablony i preferencje powiadomień |
| Raporty | Sprzedaż, godziny kadry, rozliczenia i wpisy wypłat |

[Katalog seeda](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/seed/README.md) opisuje konta i warunki każdego scenariusza.

Daty wielu przykładów zależą od tygodnia pierwszego wykonania seeda. Restart backendu zachowuje terminy, ważność karnetów i zmiany w rezerwacjach. Do demonstracji z aktualnymi datami użyj osobnej, świeżej bazy.

Seed zakłada konta aplikacyjne w PostgreSQL. Użytkowników i hasła Firebase przygotowuje się osobno zgodnie z [instrukcją uruchomienia](Local-development).

## Przegląd stanu

```sh
docker compose exec postgres psql -U YOUR_LOCAL_DB_USER -d zpi_studio
```

```sql
SELECT installed_rank, version, description, type, success, installed_on
FROM flyway_schema_history
ORDER BY installed_rank;

SELECT current_database(), current_user, version();
```

Do przeglądania danych można też użyć klienta PostgreSQL z parametrami z tabeli połączeń. Salda, rezerwacje i rozliczenia zmieniaj przez aplikację, aby zachować powiązane wpisy księgi i historii.

## Osobna baza do demonstracji

```sh
docker compose exec postgres createdb -U YOUR_LOCAL_DB_USER zpi_studio_demo
```

Uruchom backend w IDE z `SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/zpi_studio_demo` i profilem `dev`. Domyślna usługa Compose ma cel `zpi_studio` wpisany w konfiguracji; zmiana celu wymaga nadpisania konfiguracji usługi. Każdy backend musi mieć własny wolny port.

## Kopia lokalnej bazy

```sh
docker compose exec postgres pg_dump -U YOUR_LOCAL_DB_USER -d zpi_studio -Fc -f /tmp/zpi_studio.dump
docker compose cp postgres:/tmp/zpi_studio.dump ./zpi_studio.dump
```

Ten wariant zapisuje plik binarny w kontenerze, a następnie kopiuje go na hosta; działa także ze starszym PowerShell. Kopia zawiera dane aplikacji i wymaga ochrony dostępu.

Próby odtworzenia wykonuj w nowej bazie. Przed przełączeniem aplikacji sprawdź historię Flyway i ważne procesy. Zmiana obrazu backendu nie cofa schematu bazy.

Backup Cloud SQL i PITR opisuje [utrzymanie](Operations). Kopie PostgreSQL, załączników i tożsamości Firebase są oddzielnymi elementami odtwarzania systemu.

## Źródła

- [Konfiguracja Flyway/JPA/profili](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml), [profil seed](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application-seed.yml).
- [Migracje](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration), [seed](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/seed).
- [Kontrola numeracji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/scripts/check_db_numbering.py), [Testcontainers](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/TestcontainersConfiguration.java).
- [Compose](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docker-compose.yml), [Cloud SQL](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/database.tf).
