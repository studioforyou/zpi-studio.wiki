# Wysyłka maili

Aplikacja wysyła maile dwiema niezależnymi drogami: własnym backendem przez Brevo (zaproszenia) oraz Firebase Authentication (reset hasła).

## Co wysyła maile

| Funkcja | Kto wysyła | Treść i adresat |
| --- | --- | --- |
| Zaproszenie z panelu admina (`POST /api/v1/invitations`) | backend, Brevo | „Zaproszenie do studioforyou” z przyciskiem **Aktywuj konto**, ważne 7 dni |
| Konto założone przez trenera (`POST /api/v1/me/trainees/invitations`) | backend, Brevo | to samo zaproszenie, w treści: „Twój trener … założył Ci konto …” |
| Reset hasła („Nie pamiętam hasła”) | Firebase Authentication | mail z linkiem do ustawienia nowego hasła na stronie Firebase |
| Komunikaty admina, zastępstwa, urlopy, zmiany w cyklu, wiadomości | nie są mailami | push (FCM) i skrzynka w aplikacji |

## Budowa: moduł `communication/mail`

- `EmailSender` to interfejs z jedną metodą `send(EmailMessage)`. Wiadomość ma adres i imię odbiorcy, temat, treść HTML oraz alternatywną treść tekstową.
- Implementację wybiera zmienna `MAIL_PROVIDER`:
  - `LOG` (domyślnie lokalnie i w testach) nic nie wysyła, tylko zapisuje w logu backendu adres, temat i treść tekstową. Link z zaproszenia można skopiować z logu.
  - `BREVO` wysyła przez REST API Brevo (`POST https://api.brevo.com/v3/smtp/email`, nagłówek `api-key`). Nadawca musi być zweryfikowany w Brevo (Senders).
- Przy `BREVO` bez ustawionego `BREVO_API_KEY` backend nie wstaje (błąd konfiguracji).
- Jeśli dostawca odrzuci mail albo jest nieosiągalny, `EmailSender` rzuca `EmailSendingException`.
- Treść zaproszenia jest w `InvitationMailer` (`communication/invitation`): nazwa studia i strefa czasowa (daty `dd.MM.yyyy`) pochodzą z konfiguracji studia, dane wstawiane do HTML są escapowane.

### Co się dzieje przy błędzie wysyłki

Mail zaproszenia wysyła się w tej samej transakcji, w której powstaje konto. Gdy wysyłka się nie uda, cała transakcja jest wycofywana (nie powstaje konto ani zaproszenie), a wywołujący dostaje `502 EMAIL_NOT_SENT`. Panel admina pokazuje to jako alert, a aplikacja trenera jako komunikat o błędzie. Można spróbować ponownie.

## Konfiguracja

| Zmienna | Domyślnie | Znaczenie |
| --- | --- | --- |
| `MAIL_PROVIDER` | `LOG` | `LOG` albo `BREVO` |
| `MAIL_FROM` | `no-reply@studioforyou.local` | adres nadawcy; przy Brevo musi być zweryfikowany |
| `MAIL_FROM_NAME` | `STUDIO FOR YOU` | nazwa nadawcy |
| `BREVO_API_KEY` | puste | klucz API Brevo (sekret, nigdy w repozytorium) |
| `INVITATION_LINK_BASE_URL` | `http://10.0.2.2:5173/invite` | baza linku w mailu (strona `/invite` panelu) |
| `INVITATION_VALID_FOR` | `7d` | ważność linku |

Lokalnie wartości ustawia się w `.env` (wzór w `.env.example`), a `docker-compose.yml` przekazuje je do backendu.

## Stage (Terraform)

Moduł `infrastructure/modules/app` ustawia w Cloud Run `MAIL_PROVIDER=BREVO`, `MAIL_FROM` (zmienna Terraform `mail_from`, adres zweryfikowany w Brevo) i `INVITATION_LINK_BASE_URL`. `BREVO_API_KEY` backend czyta z Secret Managera, z sekretu `zpi-stage-brevo-api-key`.

Terraform tworzy sam sekret, **bez wartości**, żeby klucz nie trafił do stanu Terraforma. Cloud Run nie uruchomi rewizji, dopóki sekret nie ma wersji, więc przy pierwszym wdrożeniu:

```bash
terraform apply -target=module.app.google_secret_manager_secret.brevo_api_key
printf '%s' 'xkeysib-...' | gcloud secrets versions add zpi-stage-brevo-api-key --data-file=- --project=<project_id>
terraform apply
```

Zmiana klucza: dodać nową wersję sekretu tym samym poleceniem i wdrożyć nową rewizję (albo `terraform apply`). Konto Brevo, weryfikacja nadawcy, klucz i `terraform apply` należą do Krzyśka lub Damiana.

## Reset hasła (Firebase)

Mail resetu hasła nie przechodzi przez nasz backend ani Brevo. Aplikacja wywołuje `FirebaseAuth.sendPasswordResetEmail`, a Firebase wysyła mail i hostuje stronę z nowym hasłem. W konsoli Firebase (osobno dla każdego projektu) właściciel projektu ustawia:

1. **Authentication → Templates → Password reset**: język polski oraz temat i treść.
2. Tamże: nazwę nadawcy i opcjonalnie własny adres nadawcy (wymaga zweryfikowanej domeny). Bez tego maile przychodzą z `noreply@<projekt>.firebaseapp.com`.
3. Własny adres strony resetu tylko wtedy, gdy ma być na naszej domenie; domena musi być w **Authentication → Settings → Authorized domains**.
4. **Authentication → Settings → User actions**: zostawić włączoną ochronę przed wyliczaniem adresów e-mail.

Aplikacja zawsze pokazuje ten sam komunikat sukcesu, niezależnie od tego, czy konto istnieje. Szczegóły ekranu: strona *Password reset*.

## Testowanie lokalne

**Bez konta Brevo (`LOG`).** Zostaw `MAIL_PROVIDER=LOG`, uruchom `docker compose up --build`, zaproś osobę z panelu i skopiuj link z logu backendu (wpis „E-mail not sent (app.mail.provider=LOG)”).

**Z prawdziwą wysyłką (`BREVO`).**

1. W `.env` ustaw `MAIL_PROVIDER=BREVO`, `BREVO_API_KEY` i `MAIL_FROM` (nadawca zweryfikowany w Brevo). Do akceptacji zaproszenia potrzebny jest też klucz Firebase Admin w `secrets/firebase-admin.json`.
2. `docker compose up --build`.
3. W panelu jako seedowy admin zaproś adres, do którego masz dostęp. Alias Gmaila, np. `twojanazwa+klient1@gmail.com`, trafia do Twojej skrzynki i liczy się jako nowy adres.
4. Zaproszenie z trenera sprawdzisz tak samo w aplikacji mobilnej (ekran zakładania konta uczestnika).
5. Gdy dostawca odmówi (np. zły klucz albo niezweryfikowany nadawca), oczekuj `502 EMAIL_NOT_SENT` i braku nowego konta w bazie.

Link w mailu na dev i stage prowadzi domyślnie do lokalnego panelu widzianego z emulatora Androida (`10.0.2.2`), więc działa tylko na emulatorze na komputerze, na którym działa `npm run dev`. Po wystawieniu panelu publicznie ustaw `INVITATION_LINK_BASE_URL` na `https://<domena>/invite` (Terraform: `invitation_link_base_url`). Cały przebieg zaproszenia opisuje strona *Invitations*.

## Testy automatyczne

W testach backendu używany jest `LOG`, a `BrevoEmailSenderTest` sprawdza format żądania do Brevo. Testy zaproszeń sprawdzają m.in. wycofanie transakcji przy `EmailSendingException`.

## Mapa kodu

| Element | Lokalizacja |
| --- | --- |
| Interfejs i dostawcy | `backend/…/communication/mail/` (`EmailSender`, `BrevoEmailSender`, `LogEmailSender`, `MailConfiguration`, `MailProperties`) |
| Treść zaproszenia | `backend/…/communication/invitation/InvitationMailer.java` |
| Zdarzenie wyzwalające | `AccountInvited` (moduł `identity`) |
| Kod błędu | `ErrorCode.EMAIL_NOT_SENT` (502) |
| Sekret i zmienne Cloud Run | `infrastructure/modules/app/` (`secrets.tf`, `cloud_run.tf`, `iam.tf`) |
| Reset hasła | `mobile/lib/core/auth/firebase_auth_repository.dart` |

## Dodawanie nowego maila

1. Wstrzyknij `EmailSender` i zbuduj `EmailMessage` (HTML plus tekst), escapując dane użytkownika (`HtmlUtils.htmlEscape`).
2. Zdecyduj, czy błąd wysyłki ma wycofać operację (jak zaproszenia, `502 EMAIL_NOT_SENT`), czy tylko trafić do logu.
3. Napisz test z `LOG` albo z podstawionym `EmailSender`.
