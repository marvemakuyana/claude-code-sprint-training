# finchatbot-full-bulldozer — Day 2 runbook

## What this repo is
Monorepo for the FinChatBot platform: Node/Hapi 16 + PostgreSQL backend (`server/`,
flyway migrations in `databases/`), legacy CMS/dashboard, multiple frontend widgets.
Active per-client widget code lives in `client_knockout/src/clients/<clientname>/`.
The `client/` React app referenced by README.md/docker-compose-local.yml/dockerfile-local
no longer exists (removed in b979ee4e) — those files are stale.

## Running locally (Docker route)
1. `.env` / `.env.local` — create at repo root with local Postgres creds (throwaway password, never a real environment's).
2. Local Postgres: `docker run -d --name fcb-postgres-local --network fcb-local -p 5433:5432 -e POSTGRES_USER=finchatbot -e POSTGRES_PASSWORD=<local> -e POSTGRES_DB=finchatbot_local postgres:9`
3. Migrate: `flyway/flyway:6` container against that Postgres (93 migrations as of Aug 2026). **Must use flyway 6/7/8** — 9+ refuses to talk to Postgres 9.6.
4. Server: build/run inside a `node:18` container (repo's Dockerfiles specify `node:9`, too old for modern `tsc`). Requires two local `server/package.json` pins to compile: `@types/node: 9.6.5` (devDependency), `@types/glob: 7.2.0` (override) — both transitive-only, drift to "latest" without them, which broke a second build attempt with unrelated type errors days after the first.
5. **Gotcha:** `tsc && cp -r node_modules ...` — if `tsc` reports type errors, `noEmitOnError: false` means JS still gets emitted, but `&&` skips the `node_modules` copy, causing a false `Cannot find module` failure that looks like a build failure but isn't.
6. Verify: `curl http://localhost:38000/fcb/v1/getUserSessionStatus` → expect `noTokenSupplied`. **Open question:** unclear whether this route actually round-trips the DB or short-circuits before it — worth confirming, since it's used as "proof of DB connectivity" but that wasn't independently verified.

Confirmed running successfully on 2 separate machines (Saahirah's, Marvellous's) — satisfies the sprint's "≥2 machines" bar.

## Deploy flow (no CI/CD)
No Jenkins/GitHub Actions/any CI exists. A developer manually runs a shell script
(`build_scripts/docker_deploy_server.sh -s <project> -e <env>`), which:
tars source dirs → `scp`s to `root@finchatbot.com:/tmp/` (port 34219) → Slack-notifies `#docker-server-logs` → SSHs in, pulls `.env` from `/etc/finchatbot/<project>/<env>/.env` (server-side only, not in this repo) → `docker-compose down/build/up -d`.

**Key finding:** dev/qa/uat/prod/live are not separate servers — all the same host (`finchatbot.com`), differentiated only by docker-compose project name and which `.env` gets copied in. "Promotion" is just re-running the script with a different `-e` flag; there's no gated pipeline or order enforcement.

## Security flag (separate from this sprint — escalate directly)
`create_host.sh` has a plaintext DB password, an encryption string, and two live Slack webhook URLs committed in source, duplicated across other deploy scripts. Recommend rotating and reviewing git history — flagged to Thabelo directly, not just filed here.

## Diagnosis: local test suite (test_server_local.sh)
Ran compile → lint → unit tests locally to find a genuine, independently-traced issue (distinct from Saahirah's `authSignInWeb` finding):

- **Compile:** clean once `server/package.json`'s `@types/node` pin is actually installed (`npm install`) rather than just staged.
- **Lint:** 152 pre-existing issues, never enforced (`tslint --force` always exits 0) — accumulating debt, not blocking anything.
- **13 DB-backed unit tests + all 13 integration tests hang ~30s each**, root cause isolated via a controlled comparison: the pinned `pg@5.2.1` driver (via `sequelize@3.32.1`) never completes `Client.connect()` against the local Postgres 9 container, while a modern `pg@8` and raw `psql` both connect in ~32ms against the identical container/credentials. Sequelize's `pool.acquire: 30000` timeout is exactly the observed hang duration.
- One real config gap: `encryptionHelperTests` fails because `REACT_APP_ENCRYPTION_STRING`/`REACT_APP_ENCRYPT` aren't set anywhere locally — needs a throwaway value, **not** the real one found hardcoded in `create_host.sh`.
- One stale test reference (`norlamFileReaderTest.js` — source deleted, script still references it, silently no-ops).

**Connecting insight:** this finding and Saahirah's `authSignInWeb` hang share the same root pattern — old pinned dependencies misbehaving under modern tooling/Node versions, not application logic bugs. Worth treating as a systemic risk area, not two unrelated bugs.

## To get the suite fully green locally
1. `cd server && npm install` (installs the already-staged `@types/node` fix)
2. Add a PostgreSQL JDBC driver to local Homebrew Flyway's `libexec/drivers/`
3. Create `.env.test` with real local DB creds + throwaway encryption/mailgun/AWS/ES values
4. Remove the `norlamFileReaderTest.js` line from `test_server_local.sh`

No application or test files were modified in this diagnosis — all read-only exploration plus ad-hoc scratch scripts outside the repo.
