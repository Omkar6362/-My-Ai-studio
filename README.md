# OMKAR AI STUDIO

A private, Hindi-first video creation and publishing workspace focused on **one authorized YouTube channel and one authorized Instagram Professional account**. This repository is a secure starter implementation with a working web application structure, account/authentication endpoints, provider OAuth flows, rights-register upload flow, AI script generation, and separate queued publishing adapters.

> **Important delivery status:** This is not yet a fully autonomous 24/7 AI video factory. The included web and worker source is a foundation. Voice synthesis, image/video generation, full FFmpeg editing orchestration, thumbnail generation, trends, analytics synchronization, notifications and autonomous topic-to-publish automation are not complete. Those modules are deliberately shown as inactive rather than returning fake data. You must supply provider credentials, enable the required APIs, configure public media storage, and complete a production security review before using real accounts.

## What is implemented

- First-owner registration (one private owner account), email OTP verification, login, logout, forgot/reset password, Argon2id password hashing, optional authenticator-app TOTP, database-backed sessions, session revocation, login/security events and rate limiting.
- CSRF double-submit validation, same-origin checks, HttpOnly/SameSite session cookie, encrypted OAuth tokens (AES-256-GCM), hashed OAuth state, parameterized Prisma queries, CSP/security headers and audit records.
- Editable YouTube and Instagram profile URLs kept separate from the OAuth-authorized publishing destinations.
- Google OAuth for YouTube channel identity, upload/read scopes, token refresh and a YouTube Data API upload adapter.
- Meta Facebook Login path for an Instagram Professional account linked to a Facebook Page, including permission checks and a Reel publishing adapter. The code intentionally does not pick one when multiple eligible IG accounts are discovered.
- Hindi script generation through the OpenAI Responses API when a server-side key is configured, plus approximate token-cost tracking and daily/monthly budget gates.
- Video master upload (MP4/MOV/WebM, up to 300 MB), SHA-256 digest, file storage, rights metadata and license evidence URL capture.
- Pre-publish copyright/safety triage (green/yellow/red), human review gate for yellow, red status block and a warning that heuristic checks are not legal clearance.
- Separate YouTube and Instagram publishing rows, Redis/BullMQ delayed jobs, independent retry records and a persistent publishing history.
- Emergency pause and a manual-approval-only publishing mode.
- Responsive dashboard shell with navigation for all requested areas; unfinished modules are visibly labeled inactive.

## Not implemented / external prerequisites

- No automated plagiarism database, Content ID/audio fingerprint scanning, legal clearance or guarantee against claims/strikes.
- No full video generator, Hindi TTS, AI visual provider, subtitle pipeline, thumbnail generation, timeline editor, render orchestration or reusable brand template engine.
- No live trend research, audience insights synchronization, comments analytics/replies, community post automation, story/carousel generation or cross-platform performance dashboard.
- No fully automatic content lifecycle. The API currently accepts only `MANUAL_APPROVAL`; scheduling delays an approved publish job until its chosen time.
- No Google OAuth verification, Meta app review, Page Publishing Authorization (PPA), or production credentials are bundled.
- No delivery guarantee for exactly-once publication across third-party APIs. The application prevents duplicate local jobs and skips records already marked published, but an ambiguous network failure after a remote service accepts an upload may need manual reconciliation.

## Stack

- Next.js 15 / React 19 / TypeScript / Tailwind CSS
- Node.js worker / BullMQ / Redis
- PostgreSQL / Prisma
- FFmpeg installed in the worker container (helper included; full render workflow is not yet wired)
- Google YouTube Data API, Meta Graph API and OpenAI API through server-side credentials

## Quick start with Docker Compose

1. Install Docker Engine or Docker Desktop with Compose v2.
2. Copy the example environment file:

   ```bash
   cp .env.example .env
   ```

3. Generate secrets and paste the values into `.env`:

   ```bash
   openssl rand -hex 24      # POSTGRES_PASSWORD
   openssl rand -base64 32   # TOKEN_ENCRYPTION_KEY (exactly 32 decoded bytes)
   openssl rand -hex 32      # OTP_PEPPER (at least 24 characters)
   openssl rand -hex 32      # MEDIA_LINK_SECRET (at least 32 characters)
   ```

4. For local Docker use, the sample PostgreSQL password is only a placeholder. Replace it with a generated value before deployment. `NODE_ENV=production` is used by Compose so session cookies receive the Secure attribute; when running the app directly for local development, set `NODE_ENV=development` and use the local database URL.
5. Start the stack:

   ```bash
   docker compose up --build
   ```

   The `migrate` service applies the checked-in Prisma migration before the web app and worker start.
6. Open `http://localhost:3000`, register the initial owner email, and enter the emailed OTP.

For local development without Docker, start PostgreSQL and Redis separately, install workspace packages with `npm install`, copy `.env.example` to `.env`, set `DATABASE_URL` to `localhost` and `REDIS_URL=redis://localhost:6379`, and point `STORAGE_ROOT` to the same absolute writable directory for both processes. Set `NODE_ENV=development` for plain HTTP localhost development. Run `npx prisma migrate deploy --schema=prisma/schema.prisma`, then run `npm run dev` and `npm run dev:worker` in separate terminals.

## Required environment variables

| Variable | Purpose |
|---|---|
| `APP_URL` | Canonical externally reachable app URL; must match OAuth redirect origin |
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis connection for rate-limits and BullMQ |
| `TOKEN_ENCRYPTION_KEY` | Base64-encoded 32-byte AES-256-GCM key |
| `OTP_PEPPER` | Server-only HMAC pepper used for email OTP hashes |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | Email OTP and password-reset delivery |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` | Google OAuth web application credentials |
| `META_APP_ID`, `META_APP_SECRET`, `META_REDIRECT_URI`, `META_GRAPH_VERSION` | Meta app OAuth and Graph API settings |
| `OPENAI_API_KEY` | Optional Hindi script generation |
| `STORAGE_ROOT` | Shared web/worker media volume root; Docker default `/data/media` |
| `PUBLIC_MEDIA_BASE_URL`, `MEDIA_LINK_SECRET` | Required for public HTTPS media delivery used by the Instagram Reel API |
| `MONTHLY_AI_BUDGET_INR`, `DAILY_AI_BUDGET_INR` | Script-generation estimated spend guardrails |

All secrets must remain on the server. Do not add them to `NEXT_PUBLIC_*` variables or commit `.env`.

## Google / YouTube setup

1. Create a Google Cloud project, enable YouTube Data API v3 and configure an OAuth consent screen.
2. Create an OAuth client of type **Web application**.
3. Add the exact redirect URI `https://YOUR_DOMAIN/api/oauth/youtube/callback` to the client.
4. Set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `GOOGLE_REDIRECT_URI` on the server.
5. The application asks for `youtube.upload` and `youtube.readonly`; the user must authorize the channel that should receive uploads.
6. Google may require OAuth consent-screen verification or test-user configuration before general access.

The worker uploads using the YouTube Data API. The Dual Publishing screen allows `private`, `unlisted` or `public` visibility; `private` is the default. The optional queue time controls when the worker uploads the file, not a later YouTube-native visibility transition.

## Meta / Instagram setup

This starter implements the **Facebook Login + linked Facebook Page** path. It expects an Instagram **Business or Creator** account linked to a Facebook Page, plus the Meta permissions `pages_show_list`, `pages_read_engagement`, `instagram_basic`, and `instagram_content_publish`.

1. Create/configure a Meta developer app and add the Instagram Graph API / Facebook Login products required by the chosen app setup.
2. Add the exact redirect URI `https://YOUR_DOMAIN/api/oauth/instagram/callback`.
3. Set `META_APP_ID`, `META_APP_SECRET`, `META_REDIRECT_URI` and a currently supported `META_GRAPH_VERSION`.
4. Obtain the required permissions and complete Meta App Review / business verification steps that apply to your app.
5. Connect the IG Professional account to its Facebook Page and review whether Page Publishing Authorization (PPA) is required.
6. Set `PUBLIC_MEDIA_BASE_URL` to an externally reachable HTTPS origin that serves the app's signed media route. Meta must be able to fetch the video URL from its servers. Keep the same volume mounted by the web and worker containers.

If multiple eligible Instagram accounts are returned, the connection fails closed rather than selecting one automatically. Disconnecting Instagram removes the locally stored token, but this starter does not revoke the Meta app grant through the Graph API; also remove the app from the Facebook/Instagram account's business/app settings when you want the provider grant revoked. Instagram Page-token renewal is not automated here, so reconnect if Meta reports an expired/revoked permission.

## First-owner bootstrap

Registration is intentionally restricted to the first owner so an exposed public registration form cannot create additional accounts. User invitations/role management are not implemented in this starter. Keep the app behind an access-controlled deployment until these workflows are added.

## Media and publishing workflow

1. Connect the intended YouTube and/or Instagram destination in **Account Connections**.
2. Generate a Hindi script (requires `OPENAI_API_KEY`) or create a video project through the application API.
3. Produce/edit/render a real master video externally for now; upload that file in **Dual Publishing**.
4. Record the asset rights category. Public-domain and licensed categories require an evidence URL and explicit human confirmation; original media requires confirmation of ownership/creation.
5. Read the Copyright & Safety report. Yellow requires human review; red blocks publishing.
6. Select the intended platform(s), verify the destination account names and approve the queue job. The two platforms track status independently.
7. Monitor **Per-platform publishing history** for success/failure and use an independent retry only after reviewing the platform's state.

For Instagram, Meta's API requires a publicly reachable media URL. The signed media route is a bearer-capability URL; anyone who obtains the exact URL may fetch that media until the signing secret is rotated. Use an object store/CDN and short-lived signed URLs for a hardened production deployment.

## API route overview

- `POST /api/auth/register`, `/verify`, `/login`, `/logout`, `/forgot`, `/reset`
- `POST /api/auth/totp` (`setup`, `enable`, `disable` actions)
- `GET /api/auth/csrf`, `GET /api/auth/me`, `POST /api/auth/sessions/revoke`
- `GET|PUT|DELETE /api/settings/accounts`
- `PATCH /api/settings/preferences`
- `GET /api/oauth/youtube/start`, `GET /api/oauth/youtube/callback`
- `GET /api/oauth/instagram/start`, `GET /api/oauth/instagram/callback`
- `POST /api/studio/scripts`, `GET /api/studio/videos`
- `POST /api/media/upload`, `GET /api/media/public/:assetId`
- `POST /api/publishing/approve`, `GET /api/dashboard/summary`, `GET /api/health`

All mutating browser requests require the CSRF cookie/header pair and same-origin checks. OAuth callbacks are state-bound and server-side.

## Operational/security notes before production

- Terminate TLS at a trusted reverse proxy and set `APP_URL` to the HTTPS origin. Review proxy trust and forwarded IP handling for your hosting environment.
- Replace every default password/secret, configure a secrets manager, set firewall rules, and restrict database/Redis to private networking.
- Review CSP for your exact Next.js deployment. The starter policy includes inline/eval allowances required by the current development framework setup; a production nonce-based CSP is preferable.
- Add a backup schedule for PostgreSQL and media storage; test restore procedures.
- Add malware scanning and media transcoding validation before accepting untrusted uploads.
- Configure log retention, alerting, dependency scanning, key rotation, incident response and session emergency lockout operations.
- Use a production object store for media. Local Docker volume storage is not a highly available media system.
- AI budget checks use estimated token costs before a request and can overshoot by the cost of a single in-flight request. They are not provider-side hard billing caps; monitor provider billing separately.
- Review platform policy, quota, app-review, copyright and privacy obligations before production use.
- Verify the exact remote post status in YouTube/Meta after any ambiguous upload timeout before retrying. Third-party publishing cannot be made mathematically exactly-once by a local queue alone.

## Development commands

```bash
npm install
npx prisma generate --schema=prisma/schema.prisma
npx prisma migrate deploy --schema=prisma/schema.prisma
npm run dev             # Next.js web app
npm run dev:worker      # BullMQ publishing worker (separate terminal)
npm test                # crypto helper tests
npm run build           # web + worker production build
```

## License

Private project scaffold. Confirm licenses for all third-party dependencies and generated/user-supplied media before deployment or distribution.
