# Deploying OpenAnalytics with Floo Postgres

[Floo](https://getfloo.com) is a platform for building and running production
web apps, with managed Postgres, auth, scheduled jobs and storage. This guide
uses only its managed Postgres: it moves **Postgres only** off your host,
while ClickHouse and the two Valkeys stay where they are, in the same
`docker compose` stack. Neon remains the recommended managed Postgres (see
[`NEON.md`](NEON.md)); this is the same shape for operators who already run
apps on Floo.

It is a change of four environment variables and one line in `.env`. It assumes
the normal install in [`/SELF-HOSTING.md`](../../SELF-HOSTING.md) - read that
first; everything here is a difference from it.

What you gain: Postgres backups become Floo's job, and one of the two stateful
volumes on your server disappears. What does not change: ClickHouse (the
events) is still on your disk and still yours to back up, and upgrading
OpenAnalytics is still `./upgrade.sh`.

## 1. Create the database

Floo's managed Postgres is attached to a Floo app, so the database needs an
app to own it. Use an app you already run on Floo, or create one for this
install. Then add Postgres to it, either by declaring it in that app's
`floo.app.toml` and deploying:

```toml
[managed.default]
type = "postgres"
```

or, for an app that already exists, with the Floo CLI:

```sh
floo services add postgres --app <your-app>
```

Dev and prod get separate databases with separate credentials. OpenAnalytics
uses the **prod** one. Nothing needs creating inside it: the `migrate`
container builds the schema on first start. See the
[Floo Postgres guide](https://getfloo.com/docs/guides/postgres) for sizing
and lifecycle details.

## 2. Copy the prod connection string

```sh
floo env get DATABASE_URL --app <your-app> --env prod --reveal-secrets
```

That prints a direct TLS connection string of the form:

```text
postgresql://<user>:<password>@<host>:<port>/<database>?sslmode=require
```

Use it as copied. It is a direct connection, not a transaction-mode pooler,
so the migration runner's session-level advisory lock (the reason
[`NEON.md`](NEON.md) insists on Neon's non-pooled string) holds for the
length of a run, and no `SET` from one client can leak into another. A
pooler is also not needed: the api, the collector and the worker each keep
one connection pool of at most ten, so the whole install uses about thirty
connections at peak.

Treat the printed string as a secret: it carries the database password, and
the read is audited on Floo's side.

## 3. Generate the configuration

Exactly as in [SELF-HOSTING.md section 2](../../SELF-HOSTING.md#2-generate-the-configuration):

```sh
cd infra/selfhost
./generate-secrets.sh --domain example.com --email you@example.com --with-geoip
```

It writes a local Postgres password into `env/postgres.env` and into four
URLs. The next step replaces those URLs. `env/postgres.env` is then unused,
and harmless.

## 4. Point the four URLs at Floo

| File                | Variable                 |
| ------------------- | ------------------------ |
| `env/api.env`       | `DATABASE_URL`           |
| `env/collector.env` | `DATABASE_URL`           |
| `env/worker.env`    | `DATABASE_URL`           |
| `env/migrate.env`   | `POSTGRES_MIGRATION_URL` |

The same string in all four. Edit them by hand, or:

```sh
FLOO_URL='postgresql://<user>:<password>@<host>:<port>/<database>?sslmode=require'
esc=$(printf '%s' "$FLOO_URL" | sed 's/[&#\\]/\\&/g')
sed -i "s#^DATABASE_URL=.*#DATABASE_URL=$esc#" env/api.env env/collector.env env/worker.env
sed -i "s#^POSTGRES_MIGRATION_URL=.*#POSTGRES_MIGRATION_URL=$esc#" env/migrate.env
grep -c sslmode=require env/api.env env/collector.env env/worker.env env/migrate.env   # 1 in each
```

The `esc` line matters if the URL contains `&`, which `sed` would otherwise
replace with the text it matched.

## 5. Take `postgres` out of the stack

Add one line to `.env`:

```sh
echo 'COMPOSE_FILE=docker-compose.yml:docker-compose.override.yml:docker-compose.floo.yml' >> .env
```

[`docker-compose.floo.yml`](docker-compose.floo.yml) moves the `postgres`
service behind a profile and stops `migrate` waiting for it. Put it in `.env`
rather than passing `-f` on the command line: `-f` stops compose from reading
`docker-compose.override.yml`, which holds your signing keys, and `.env` is
also what `upgrade.sh`, `snapshot.sh` and `rollback.sh` read.

Check it took effect. `postgres` must not be in the list:

```sh
docker compose config --services
```

It needs Docker Compose 2.24.4 or newer (`docker compose version`).

## 6. Bring it up

```sh
docker compose pull
docker compose up -d
docker compose logs -f migrate     # "migrate_finished" on an empty database
docker compose ps                  # no oa-postgres; everything else healthy
```

Then continue with [SELF-HOSTING.md section 4, Claim it](../../SELF-HOSTING.md#4-claim-it).

## Running it

**Backups.** The `pg_dump` line in SELF-HOSTING.md's Backups section talks to
the local container and does not apply. For a copy that lives off Floo,
`floo db dump --app <your-app> --env prod -o oa-pg-$(date +%F).sql` runs your
local `pg_dump` (PostgreSQL 17 or newer) against the prod database, or run
`pg_dump "$FLOO_URL"` from any machine whose `pg_dump` major version is at
least the server's. Check the
[Floo Postgres guide](https://getfloo.com/docs/guides/postgres) for the
restore window Floo itself keeps, and do not rely on it reaching further
back than it says.

ClickHouse still needs the backup SELF-HOSTING.md describes; nothing about
it changed.

**Upgrades.** `./upgrade.sh` works as documented. Its snapshot holds
ClickHouse and the configuration only, because Postgres is not on this host
to copy, and it prints the instant the stack stopped:

```text
snapshot: Postgres is not part of this stack - it is NOT in this snapshot
          nothing writes to it from now until the stack starts again;
          to go back, restore your provider's Postgres to <timestamp>
```

Nothing writes to Postgres between that instant and the upgraded stack
starting, so that timestamp is the matching point for Postgres. Take a
`floo db dump` just before upgrading, so the rollback path does not depend
on Floo's restore window reaching back far enough. `./rollback.sh` restores
ClickHouse and the configuration, then **stops with the stack down**: restore
Postgres to that timestamp (or load the dump) before starting it. Starting
earlier would run the old images against the new schema.

**Expect the compute to stay active.** The worker queries Postgres
continuously (the job queue, the outbox, its heartbeat), so an OpenAnalytics
database is rarely idle long enough to scale to zero. Size the Floo database
for a compute that runs all the time; the Postgres guide covers `size` and
`keep_warm`.

**Coolify and Dokploy.** This guide is written for the Docker Compose
install. The platform compose files spell the Postgres URL inline rather
than in `env/*.env`, so the same four variables have to change in the
platform's editor, and the `postgres` service has to be removed there. We
have not walked that path end to end yet.

**Deleting the Floo app deletes the database.** The app owns it, so removing
the app or its Postgres service destroys the control plane. Keep the app for
as long as the install runs.

## Moving an existing install to Floo

If you already run OpenAnalytics with the bundled Postgres, copy the data
across, then follow steps 4-6. The stack is down for as long as the copy
takes; for a control-plane database that is usually seconds to a few
minutes.

```sh
cd infra/selfhost
docker compose stop api collector worker realtime gateway web

# Dumped by the local server's own pg_dump and restored with its psql, in one
# pipe. A dump restores into the same or a newer major version.
docker compose exec -T postgres pg_dump -U openanalytics --no-owner --no-privileges openanalytics \
  | docker compose exec -T postgres psql "$FLOO_URL" -v ON_ERROR_STOP=1 -q
```

`--no-owner --no-privileges` because the objects are owned by `openanalytics`
locally and by the Floo database role there. `ON_ERROR_STOP` so that a
failure stops the copy instead of leaving a half-restored database that
looks complete.

Then stop the local Postgres, so nothing can write to the copy you are
leaving:

```sh
docker compose stop postgres
```

Then steps 4 and 5, and `docker compose up -d`. The `migrate` container
finds every migration already applied and changes nothing.

Keep the old `pg-data` volume until you have signed in and seen your sites.
It is outside the stack from then on, so `docker compose down -v` does not
remove it either; `docker volume rm openanalytics_pg-data` does, and is the
one step here that cannot be undone.
