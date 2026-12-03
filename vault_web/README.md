# VAuLT Backend (vault_web)

The VAuLT backend is a [Yii 2](https://www.yiiframework.com/) "advanced" template
application. It's actually two separate Yii applications sharing common models
and configuration:

- **`frontend`** (Docker: port `80`, `vault-api.your-domain.example`): a JSON API
  (`frontend/controllers/ApiController.php`, routed at `/api/*`) consumed by the
  [iOS app](../vault_ios/README.md). This is the host you'll point the iOS app's
  `serverURLString` at.
- **`backend`** (Docker: port `89`, `vault.your-domain.example`): the
  browser-based authoring/admin UI where designers build quests, tasks, and
  media, and manage users.
- **`console`**: CLI commands and database migrations, run via `yii`.
- **`common`**: models, shared config, and Google OAuth credentials used by
  both apps.

## Requirements

- Docker and Docker Compose.
- *Optional:* a Google Cloud OAuth 2.0 **Web application** client, only needed for the "Sign in with Google" button. Username/password login works without it.

## Quick start (Docker)

All commands below are run from `vault_web/` unless noted.

1. **Generate local environment config.**
   ```bash
   cd vault/
   ./init
   ```
   Choose the `Development` environment.

2. **Point the app at the Docker MySQL service.** Edit
   `vault/common/config/main-local.php`: change the `dsn` host from
   `localhost` to `mysql` (the Compose service name), and match the
   username/password to `docker-compose.yml`'s `MYSQL_USER` /
   `MYSQL_PASSWORD` (defaults: `yii2advanced` / `secret`). Those env vars
   don't auto-wire into the app. This file is the only place DB credentials
   are read from.

3. **Start the containers.** Google OAuth setup is optional (see below).
   Return to `vault_web/`:
   ```bash
   cd ..
   docker compose up -d --build
   ```

4. **Load the schema and seed demo data:**
   ```bash
   docker compose exec -T mysql mysql -uyii2advanced -psecret yii2advanced < Database/initial-tables.sql
   docker compose exec -T mysql mysql -uyii2advanced -psecret yii2advanced < Database/starterData.sql
   ```

   For Canvas integration, apply the attempt table migration below after
   loading the base schema. The starter data supplies local users and task
   types. Create an active test quest to populate the Canvas picker.

5. **Log in.** Visit `http://localhost:89/` for the admin UI and sign in with
   the demo account seeded in `starterData.sql`:
   - username: `admin`
   - password: `password_0`

   Change or remove this account before using the instance for anything real.

## Canvas gateway integration

The Canvas gateway uses a shared API key for read-only Vii endpoints and a
separate secret for signed attempt hooks.

For Docker Compose, copy [`.env.example`](.env.example) to `.env` in
`vault_web/` and fill in the values. For a hosted deployment, set the same
variables on the Vii PHP service.

| Vii PHP variable | Value |
| --- | --- |
| `GATEWAY_API_KEY` | Same value as the gateway's `VII_GATEWAY_KEY`. |
| `GATEWAY_HOOK_SECRET` | Same value as the gateway's `VII_HOOK_SECRET`. |
| `GATEWAY_HOOK_URL` | Public gateway URL, for example `https://gateway.example.com/api/hooks/vii/attempt`. |

Use two different random secrets of at least 32 characters and use HTTPS
for the hosted hook URL. Keep the populated `.env` out of Git. Point the
gateway's `VAULT_API_URL` at the Vii frontend origin, without an `/api` suffix.
Use the same Vii environment as the iOS app.

To reload the environment on an existing local deployment, run from
`vault_web/`:

```bash
docker compose up -d --force-recreate vault
```

Apply the attempt table migration after loading the base schema:

```bash
docker compose cp Database/migrations/create_quest_attempt.sql mysql:/tmp/create_quest_attempt.sql
docker compose exec -T mysql sh -c \
  'mariadb -uyii2advanced -psecret yii2advanced < /tmp/create_quest_attempt.sql'
```

The protected gateway endpoints are:

- `GET /gateway/experiences`
- `GET /gateway/attempt-state?username=...&quest_id=...`

Both require the `X-Gateway-Key` request header.

Attempt hooks include `X-Vii-Timestamp` and `X-Vii-Signature` headers. The
signature covers the exact request body and is valid for five minutes.

### Retry pending hooks

Verify the retry command manually:

```bash
docker compose exec -T vault php yii gateway-hook/resend 50
```

Run it once per minute in production. For example, a Linux host cron entry is:

```cron
* * * * * cd /absolute/path/to/vault_web && /usr/bin/docker compose exec -T vault php yii gateway-hook/resend 50 >> /var/log/vii-gateway-hook.log 2>&1
```

Use one scheduler per deployment. The command prints the number of due and
confirmed deliveries. Retryable failures use delays of 1, 2, 5, 10, and 30
minutes, followed by hourly attempts, with a maximum of 10 tries. Permanent
client failures such as HTTP 400, 401, and 410 are not retried.

On Windows, create a Task Scheduler action that runs once per minute:

```text
Program: powershell.exe
Arguments: -NoProfile -Command "Set-Location 'C:\path\to\vault_web'; docker compose exec -T vault php yii gateway-hook/resend 50"
```

### Integration tests

The integration suite is intended only for the local demo database. It creates
temporary users, quests, tasks, attempts, and hook records, then removes them:

```bash
docker compose run --rm --no-deps vault php tests-lti/run.php
```

Current limitation: a retried completion hook rebuilds readable task responses
from the current `user_task` rows. If task progress is reset or edited before a
pending hook is confirmed, the retried content may differ from the original
completion while the stored score remains unchanged. Freezing historical
responses requires a separate data-retention and schema decision.

## Google OAuth setup (optional)

These backend settings are only needed if Google Sign-In is enabled in a
client build. The checked-in iOS build currently has Google Sign-In disabled.

One Google Cloud OAuth **Web application** client, used in two places on the
backend, plus a paired **iOS** client for the mobile app (see
[vault_ios/README.md](../vault_ios/README.md)):

1. Copy `vault/common/config/google_credentials.json.example` to
   `google_credentials.json` in the same directory, and fill in your web
   client's `client_id`, `project_id`, and `client_secret`.
2. Copy `vault/frontend/config/client_secret.json.example` to
   `client_secret.json` in the same directory, and fill in the same
   `client_id` / `client_secret`.
3. If re-enabling Google Sign-In for iOS, configure the matching Web client ID
   and the iOS client ID in the app.

## Keeping `composer.json` in sync

There are **two** `composer.json` files:

- `vault/composer.json`: used for local development (`composer install`
  outside Docker).
- `docker-build/composer.json`: copied into the Docker image during build,
  before the `vault/` source is mounted in.

## Directory layout

```
vault/
  common/       shared config, models, and Google OAuth credentials
  console/      CLI commands and database migrations
  backend/      browser-based authoring/admin app (port 89)
  frontend/     JSON API consumed by the iOS app, at /api/* (port 80)
  environments/ environment-specific config templates (used by ./init)
  vendor/       Composer dependencies
docker-build/   Dockerfile, Apache vhost config, and the Docker-image composer.json
Database/       SQL schema (initial-tables.sql), demo seed data (starterData.sql)
docker-compose.yml
```

`vault/LICENSE.md` covers the original [Yii 2 Advanced Project
Template](https://github.com/yiisoft/yii2-app-advanced) scaffold this project
was built on (`init`, `environments/`, etc.). VAuLT's own code is licensed
under the root [`LICENSE.txt`](../LICENSE.txt) (Apache 2.0), per
[`NOTICE`](../NOTICE).
