# Baza danych, migracje i dane testowe

> Stan: `main` [`22b98bc`](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf), 6 grudnia 2026.

Ta strona opisuje pracę z bazą. Struktura danych, relacje i właściciele tabel są na stronach [Model bazy](Database-model) i [Moduły backendu](Backend-modules).

## Połączenia i trwałość danych

| Środowisko / klient | Host i port | Baza / użytkownik | Sposób uwierzytelnienia |
|---|---|---|---|
| Program na komputerze dewelopera | `localhost:5432` | `zpi_studio` / `LOCAL_DB_USER` | `LOCAL_DB_PASSWORD` z lokalnego `.env` |
| Backend w Compose | `postgres:5432` | `zpi_studio` / `LOCAL_DB_USER` | zmienne kontenera |
| Backend w IDE | `localhost:5432` | `zpi_studio` lub świadomie wybrana inna baza | `SPRING_DATASOURCE_*` procesu Java |
| Backend stage | prywatny adres Cloud SQL, `5432` | `zpi` / `zpi_app` | hasło z Secret Manager; JDBC `sslmode=require` |

W repozytorium lokalnie i na stage używany jest PostgreSQL 18. Testy integracyjne tworzą własny kontener `postgres:18-alpine` i nie korzystają z lokalnej bazy studia.

Compose montuje `postgres_data` do `/var/lib/postgresql`. Zmiana hasła w `.env` nie zmienia automatycznie hasła już zainicjalizowanego klastra: zmienne `POSTGRES_*` obrazu inicjalizują nowy katalog danych. Nie usuwaj wolumenu tylko dlatego, że zmieniła się konfiguracja klienta.

Cloud SQL nie ma publicznego IPv4. Sam adres `db_private_ip` z Terraform nie zapewnia dostępu z laptopa; połączenie wymaga drogi do prywatnej sieci i odpowiednich uprawnień. Repozytorium nie dostarcza VPN ani bastionu. Sposób dostępu do stage trzeba uzgodnić z osobą utrzymującą środowisko.

## Odpowiedzialność Flyway i JPA

- Flyway wykonuje SQL przy starcie backendu.
- `spring.jpa.hibernate.ddl-auto=validate` sprawdza zgodność encji ze schematem. Hibernate nie tworzy i nie aktualizuje tabel.
- Wersjonowane pliki `backend/src/main/resources/db/migration/V…__….sql` tworzą schemat, ograniczenia i dane słownikowe.
- Flyway przechowuje wykonanie i sumy kontrolne w `flyway_schema_history`.
- `V1` jest jedynie migracją kontrolną z komentarzem do schematu. Model bazowy pochodzi z `V2`, a kolejne pliki rozwijają go; sam `V2` nie opisuje obecnej bazy.
- Profil `seed` dodaje do lokalizacji Flyway `db/seed`. Grupy profili `dev` i `stage` automatycznie go włączają. Pozostałe profile, np. `prod`, nie dodają tych danych przez obecną konfigurację grup.

Backend uruchamia migracje zanim zacznie przyjmować żądania. Błąd SQL, konflikt numerów albo niezgodna suma kontrolna zatrzymają start; „kontener uruchomiony” nie oznacza jeszcze gotowego API.

## Zasady zmiany schematu

1. Pobierz aktualny `main` i sprawdź nowe migracje w otwartych PR-ach.
2. Dodaj następny wolny numer `V<liczba>__opis_po_angielsku.sql`. Nie modyfikuj już wdrożonej migracji wersjonowanej.
3. Umieść zmianę przy właścicielu danych. Nowa tabela nie uprawnia innych modułów do bezpośredniego używania jej repozytorium.
4. Sprawdź migrację na pustej bazie i aktualizację bazy z poprzedniej wersji. Uwzględnij dane historyczne, wartości `NULL`, ograniczenia i uzupełnienie istniejących wierszy.
5. Uruchom kontrolę numeracji i testy używające zmienionych danych. Opisz wpływ na aktualizację i powrót do starszej aplikacji w PR-ze.
6. Zaktualizuj [model bazy](Database-model) i mapę właścicieli, jeśli zmieniła się struktura.

```sh
git fetch origin main
python scripts/check_db_numbering.py --base origin/main
```

Na opisanym commicie są **31 migracji wersjonowanych, ostatnia `V32`, oraz 32 pliki seeda, ostatni seed `35`**. Historyczne luki numerów nie są błędem. Skrypt wymaga poprawnych, unikalnych nazw, a dla plików dodawanych względem wskazanej bazy — kontynuacji numeracji bez nowej luki. Nie wykrywa natomiast błędnego biznesowo SQL, niezgodności aktualizacji danych ani wszystkich problemów współbieżności.

Nazwa seeda ma format `R__seed_<NN>_<opis>.sql` z dwucyfrowym numerem. Migracje mają format `V<liczba>__<opis>.sql`. Te wzorce mają znaczenie: niepoprawnie nazwany plik może zostać pominięty przez Flyway.

## Seed: co robi i czego nie robi

Po migracjach wersjonowanych Flyway uruchamia migracje powtarzalne `R__seed_…`. Przy kolejnych startach wracają te, których suma kontrolna się zmieniła. Dlatego kod seeda musi świadomie rozpoznawać własne przykłady, unikać duplikatów i zachowywać zmiany wykonane przez testera.

Seed dostarcza m.in.:

| Obszar | Przykłady |
|---|---|
| Tożsamość i oferta | Konta o różnych statusach, role, uczestnicy i dzieci, trenerzy, usługi i karnety |
| Grafik i rezerwacje | Zajęcia o różnych pojemnościach, terminy równoległe, rezerwacje i kolejka |
| Personalne | Pakiety, potwierdzenia, odwołania, odróbki i niezgodności |
| Organizacja pracy | Dostępność, nieobecności, zastępstwa, konsultacje i historia zmian |
| Komunikacja | Rozmowy, ogłoszenia, typy powiadomień i preferencje |
| Raportowanie | Historia aktywności, sprzedaży, godzin instruktorów i rozliczenia z wpisami wypłat |

Pełne przeznaczenie każdego zestawu opisuje [README seeda](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/seed/README.md). Nie powielamy w Wiki wszystkich identyfikatorów fixture'ów.

Wiele terminów jest liczonych względem tygodnia pierwszego wykonania seeda. Restart backendu nie przesuwa ich w przyszłość, nie odnawia ważności karnetów i nie cofa anulowanych rezerwacji. Brak „dzisiejszych” przykładów na starej bazie nie oznacza automatycznie błędu funkcji.

Seed tworzy rekordy aplikacji w PostgreSQL. **Nie tworzy kont i haseł w Firebase Authentication.** Dane logowania muszą istnieć w tym samym projekcie Firebase co konfiguracja klienta i backendu. [Uruchomienie lokalne](Local-development) opisuje założenie własnego konta.

## Sprawdzenie stanu

```sh
docker compose exec postgres psql -U YOUR_LOCAL_DB_USER -d zpi_studio
```

Przydatne zapytania tylko do odczytu:

```sql
SELECT installed_rank, version, description, type, success, installed_on
FROM flyway_schema_history
ORDER BY installed_rank;

SELECT current_database(), current_user, version();
```

Do zwykłego przeglądania użyj klienta PostgreSQL z parametrami z tabeli połączeń. Nie edytuj ręcznie sald, rezerwacji i rozliczeń, aby zasymulować działanie aplikacji: ich spójność zależy od powiązanych wpisów księgi, historii i wersji.

## Osobna baza do demonstracji

Dla świeżych dat lub eksperymentu utwórz osobną bazę zamiast resetować używaną przez innych:

```sh
docker compose exec postgres createdb -U YOUR_LOCAL_DB_USER zpi_studio_demo
```

Następnie uruchom backend z `SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/zpi_studio_demo` i profilem `dev`, np. w IDE. Domyślna usługa Compose ma nazwę bazy wpisaną wprost w `docker-compose.yml`, więc samo dodanie takiej zmiennej do `.env` nie zmieni jej celu. Nie uruchamiaj obu backendów na tym samym porcie.

## Kopia i odtworzenie

Lokalną kopię można wykonać bez przekierowywania binarnego pliku przez starszy PowerShell:

```sh
docker compose exec postgres pg_dump -U YOUR_LOCAL_DB_USER -d zpi_studio -Fc -f /tmp/zpi_studio.dump
docker compose cp postgres:/tmp/zpi_studio.dump ./zpi_studio.dump
```

Kopia zawiera dane kont, uczestników i historię; przechowuj ją jak dane aplikacji. Do prób odtwarzania przeznacz nową bazę. Nie kieruj `pg_restore --clean` na wspólną bazę. Wydanie aplikacji cofnięte na starszy obraz nie cofa automatycznie migracji Flyway.

Cloud SQL ma w Terraform włączone backupy i PITR. Nie zastępuje to próby odtworzenia ani kopii plików w GCS i tożsamości Firebase. Procedura dla stage jest opisana w [utrzymaniu](Operations).

## Źródła

- [Konfiguracja Flyway/JPA/profili](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application.yml), [profil seed](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/application-seed.yml).
- [Migracje](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/migration), [seed](https://github.com/studioforyou/zpi-studio/tree/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/main/resources/db/seed).
- [Kontrola numeracji](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/scripts/check_db_numbering.py), [Testcontainers](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/backend/src/test/java/studioforyou/pl/backend/TestcontainersConfiguration.java).
- [Compose](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/docker-compose.yml), [Cloud SQL](https://github.com/studioforyou/zpi-studio/blob/22b98bc47075851167b0ac62ed9c3327dd9ba4bf/infrastructure/modules/app/database.tf).
