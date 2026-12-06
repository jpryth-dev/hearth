# Hearth

Hearth is private, invitation-only photo sharing for a family. An admin invites people by email, members create albums and upload photos, and each album's owner chooses who can view it or add to it. There is no public sign-up and there are no passwords: you sign in with a single-use link sent to your email.

## How privacy is enforced

- **One authorization check.** `albumRole` in `src/server/data/access.ts` decides access: you own the album or you hold an `AlbumAccess` row for it. Every album and photo operation calls it through `requireAlbumRole`, and the album list on the home page filters on the same rule in its query. ESLint blocks the database client anywhere outside `src/server/`.
- **Admin is not a back door.** The admin role manages people and invitations and grants no album access.
- **Probing reveals nothing.** A missing album or photo and one you can't see both return 404. Denials are audited.
- **Photos are cleaned on upload.** The type is checked from the file's bytes, then the image is re-encoded to WebP with EXIF and GPS removed. Taken-at time, camera and GPS are kept in the database behind the album check, and GPS is never returned to the browser.
- **Files are served through signed URLs only.** The bucket is private. The app issues a 5-minute signed URL after the album check passes.
- **Tokens are hashed at rest.** Invitation links, sign-in links and session cookies are stored as SHA-256 hashes.
- **Security events are audited.** Sign-ins, invitations, access grants and revocations, denials, uploads and deletions are written to the audit log, which admins can view and export as CSV.

## Stack

- Next.js 16.3.8 (App Router)
- React 19.2.8
- TypeScript 5 (`^5`), strict mode
- PostgreSQL 16 via Prisma 7.10.0 with the `@prisma/adapter-pg` driver
- Zod 4.6.5
- sharp 0.35.5
- AWS SDK for JavaScript v3 (`@aws-sdk/client-s3` 3.1149.0)
- nodemailer 10.1.0
- Vitest 5.0.2
- Playwright 1.63.0

Local services from `docker-compose.yml`, all bound to `127.0.0.1`:

| Service | Image | Port |
|---|---|---|
| PostgreSQL | `postgres:16-alpine` | 5433 (container 5432) |
| Mailpit (catches all outgoing mail) | `axllent/mailpit:v1.31.5` | 1025 SMTP, 8025 web inbox |
| RustFS (S3-compatible storage) | `rustfs/rustfs:1.0.1` | 9000 |

## Getting started

### Prerequisites

- **Node 24.** `.nvmrc` pins it, `package.json` requires `>=24 <25`, and CI runs on the version in `.nvmrc`.
- **Docker** with Compose.
- **Free ports:** 3000 (dev server), 5433, 1025, 8025 and 9000 (services), and 3100 if you run the end-to-end tests.

### From a fresh clone

```sh
nvm use                       # Node 24 from .nvmrc
cp .env.example .env          # the defaults match docker-compose.yml
docker compose up -d          # PostgreSQL, Mailpit, RustFS
npm install
npx prisma generate           # writes the client to src/generated/prisma
npx prisma migrate dev        # applies the migrations in prisma/migrations
npx prisma db seed            # sample users and albums
npm run storage:init          # creates the photo bucket and the test bucket
npm run dev                   # http://localhost:3000
```

The generated Prisma client in `src/generated/` is in `.gitignore`. Run `npx prisma generate` after cloning and whenever `prisma/schema.prisma` changes. Prisma 7 does not regenerate it during `migrate`.

## Signing in locally

The seed creates four users. All are active and none has a password.

| Email | Role | Use it to |
|---|---|---|
| `admin@example.com` | Admin | Invite people, disable and re-enable them, read the security activity report |
| `alice@example.com` | Member | Owner: owns "Summer 2026" and "Alice's drafts", can share, rename and delete them |
| `bob@example.com` | Member | Viewer: can see "Summer 2026" but not add to it |
| `carol@example.com` | Member | Contributor: can see "Summer 2026" and upload photos to it |

The seed also adds "Admin's album", owned by the admin, and a soft-deleted album shared with Bob that should never appear for anyone. It adds no photos. Upload some as Alice or Carol.

To sign in:

1. Open http://localhost:3000 and enter one of the addresses above.
2. Open the Mailpit inbox at http://localhost:8025 and open the "Your Hearth sign-in link" email.
3. Follow the link and press **Sign in**. The link works once and expires after 15 minutes.

To start from an empty database instead, skip the seed and create the first admin with `npm run admin:create -- --email you@example.com --name "Your Name"`.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server on port 3000 |
| `npm run build` | Production build |
| `npm run start` | Serve the production build (port 3000 unless `--port` is given) |
| `npm run lint` | ESLint |
| `npm run typecheck` | Generate Next's route types, then `tsc --noEmit` |
| `npm test` | Vitest, unit and integration tests, once |
| `npm run test:watch` | Vitest in watch mode |
| `npm run test:e2e` | Playwright end-to-end tests against a production build on port 3100 |
| `npm run admin:create -- --email <email> --name "<name>"` | Create an admin account. Refuses if the email is already in use. |
| `npm run storage:init` | Create `S3_BUCKET` and `TEST_S3_BUCKET` if they don't exist (development and CI) |
| `npm run purge` | Permanently remove photos and albums soft-deleted more than 30 days ago (files first, then rows), failed uploads older than 30 days, and expired sessions and sign-in links |

Prisma commands are run with `npx`: `npx prisma migrate dev`, `npx prisma migrate deploy`, `npx prisma db seed`, `npx prisma generate`.

## Tests

The Docker services must be running and `npm run storage:init` must have created the test bucket.

```sh
npm run lint
npm run typecheck
npm test              # unit and integration
npm run test:e2e      # end to end
```

Unit tests (`src/**/*.test.ts`) need nothing external. Integration tests (`src/**/*.int.test.ts`) use PostgreSQL, Mailpit and the test bucket. They run one file at a time because they share a database.

Integration and end-to-end tests use `TEST_DATABASE_URL` and `TEST_S3_BUCKET`, never your development data. The test database name must end in `_test`. The setup truncates every table, so it refuses any other name. It creates the test database if it is missing and applies the migrations before each run.

The end-to-end suite builds the app and starts it on port 3100 against the test database and bucket. Before the first run, install the browser:

```sh
npx playwright install chromium
```

On Linux, add `--with-deps` to install the system libraries as well, as CI does.

## Project structure

```
src/
  app/                 pages, Server Actions, and two route handlers (photo upload, activity CSV export)
  components/          site header and shared UI pieces
  lib/
    schemas/           shared Zod schemas, used by both browser and server (reusable module)
  server/
    data/              authorization data-access layer: all album and photo reads and writes (reusable module)
    images/            upload size cap, content checks, EXIF/GPS stripping, resizing (reusable module)
    auth/              sessions, invitations, sign-in links, user management
    storage/           S3 client and signed URLs
    reports/           security activity report
    mail/              SMTP sending and email text
  generated/prisma/    generated Prisma client (not committed)
  proxy.ts             per-request Content-Security-Policy nonce and HSTS
  instrumentation.ts   validates configuration when the server starts
prisma/                schema, migrations, seed
scripts/               create-admin, storage-init, purge
tests/                 test setup, factories and helpers
e2e/                   Playwright tests
.github/workflows/     CI: lint, typecheck, unit, integration and end-to-end tests
```

The three reusable modules each document their contract in `index.ts`:

- `src/lib/schemas` holds one Zod schema per external input. Forms, route params, query strings and environment variables are all parsed with it.
- `src/server/data` takes the acting user as the first argument of every function and checks album access itself.
- `src/server/images` is the only code that reads or transforms uploaded image bytes.

## Configuration

Copy `.env.example` to `.env`. The defaults work with `docker-compose.yml`.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `TEST_DATABASE_URL` | Test database for integration and end-to-end tests. Its name must end in `_test`. |
| `APP_URL` | Public base URL. Links in emails are built from it, never from request headers, and the upload route checks the request's `Origin` against it. |
| `SMTP_URL` | Outgoing mail server, `smtp://` or `smtps://` |
| `MAIL_FROM` | From address on invitation and sign-in emails |
| `S3_ENDPOINT` | S3-compatible endpoint. Leave it unset for AWS S3. |
| `S3_REGION` | Bucket region |
| `S3_BUCKET` | Photo bucket |
| `S3_ACCESS_KEY_ID` | Storage access key |
| `S3_SECRET_ACCESS_KEY` | Storage secret key |
| `S3_FORCE_PATH_STYLE` | `true` for path-style addressing (RustFS, R2), `false` for AWS. Defaults to `false`. |
| `TEST_S3_BUCKET` | Bucket for integration and end-to-end tests |

An `https://` `APP_URL` turns on a `Secure` cookie with the `__Host-` prefix, the `Strict-Transport-Security` header, and `upgrade-insecure-requests` in the Content-Security-Policy. Over plain `http://`, as in local development, those are off.

The server validates its configuration at startup. If a variable is missing or malformed, it logs which one and answers every request with an error until the configuration is fixed.

## Running in production

Hearth runs as one Node 24 process with a PostgreSQL 16 database, a private S3-compatible bucket and an SMTP server.

1. Set the variables from the configuration table. `TEST_DATABASE_URL` and `TEST_S3_BUCKET` are not needed. `APP_URL` must be the public `https://` URL.
2. Create the bucket with public access off. Photos are only ever read through signed URLs. Set `S3_FORCE_PATH_STYLE=true` for R2 or RustFS. For AWS S3, leave `S3_ENDPOINT` unset and set `S3_FORCE_PATH_STYLE=false`.
3. Install, migrate and build:
   ```sh
   npm ci
   npx prisma generate
   npx prisma migrate deploy
   npm run build
   ```
4. Start with `npm run start` behind a reverse proxy that terminates TLS and sets `X-Forwarded-For`.
5. Create the first admin with `npm run admin:create -- --email <email> --name "<name>"`. Everyone else joins by invitation.
6. Schedule `npm run purge` to run daily from cron.
7. Back up the database regularly. It holds the audit log and the photo metadata, including GPS coordinates.

## Known limitations

- Requesting a sign-in link takes longer for an address that has an account, because an email is sent, so response timing can reveal membership.
- The IP address in the audit log comes from `X-Forwarded-For`, which a client can set when no proxy overwrites it. It is used only in the audit log and never for access decisions.
- The share form tells an album owner whether an email belongs to a member.
- A signed URL keeps working for up to 5 minutes after access to its album is revoked.
- Files of deleted photos and albums stay in the bucket until `npm run purge` runs past the 30-day retention period. No signed URL can be issued for them in the meantime.
