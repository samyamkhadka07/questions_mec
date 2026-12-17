# MyQuiz — MEC CEE Preparation Platform

MyQuiz is a web-based study and assessment platform for Nepal's Medical Education Commission (MEC) Bachelor-level Common Entrance Examination (CEE). It combines student practice tools with a staff workspace for managing the question bank and academic content.

<p align="center">
  <img src="docs/images/login-preview.png" alt="MyQuiz sign-in page" width="820">
</p>

## What the platform includes

### Student workspace
- Practice tests and topic-based study using verified, published questions.
- Server-scored attempts, result review, and study history.
- Bookmarks, progress analytics, recommendations, and spaced-repetition flashcards.
- Community, leaderboard, learning activities, and contribution uploads.

### Staff workspace
- Question lifecycle, taxonomy, review, moderation, and contribution workflows.
- Content ingestion and staging, processing retries, and CSV workflows.
- Operational analytics and audit-oriented administration tools.
- Role-gated administration, with Admin access requests requiring approval by a Super Admin.

> The feature list describes capabilities represented in this repository's product and architecture documentation. Availability of live data-dependent workflows requires a correctly configured Supabase project and applied migrations.

## Technology

| Layer | Technologies |
|---|---|
| Web application | Next.js 16 App Router, React 19, TypeScript |
| Styling and UI | Tailwind CSS 4, Lucide React |
| Database and identity | Supabase PostgreSQL, Supabase Auth, Row Level Security |
| File storage | Private Supabase Storage with resumable TUS uploads |
| Validation and forms | Zod, React Hook Form |
| Data visualization | Recharts |
| Testing | Vitest, Playwright, Node.js test runner |
| Deployment model | Vercel serverless routes and scheduled jobs |

## Requirements

- Node.js 22 or newer
- npm
- A Supabase project with the required database and Auth configuration

## Local development

1. Clone the repository and install the locked dependencies:

   ```bash
   git clone https://github.com/samyamkhadka07/questions_mec.git
   cd questions_mec
   npm ci
   ```

2. Create your local environment file:

   **Windows PowerShell**
   ```powershell
   Copy-Item .env.example .env.local
   ```

   **macOS / Linux**
   ```bash
   cp .env.example .env.local
   ```

3. Configure the values in `.env.local` for your own Supabase project. The example file documents the public Supabase URL/anonymous key and server-only settings used by optional integrations and scheduled jobs.

4. Apply the SQL files in `supabase/migrations/` to the intended Supabase project in filename order. Use a fresh project for a new installation; do not blindly replay migrations against a database that already contains application data.

5. Start the development server:

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000).

## Quality checks

Run the checks available in `package.json`:

```bash
npm run typecheck
npm run lint
npm test
npm run test:foundation
npm run test:e2e
npm run build
```

The combined `npm run check` command runs type checking, linting, Vitest, and the production build. Playwright browser prerequisites must be installed before running the end-to-end suite.

## Architecture notes

- Supabase PostgreSQL is the authoritative application database; Supabase Auth provides identity and Row Level Security enforces ownership.
- Quiz attempts are created from an ordered question snapshot and scored on the server. The client does not submit authoritative scores or answer keys.
- Uploads use resumable direct-to-private-Storage flows rather than sending full document binaries through a Vercel function body.
- Long-running ingestion work is represented by bounded, checkpointed database jobs that can be resumed by scheduled routes.
- AI and external-provider integrations are server-side adapters and can be configured as unavailable.
- Client-side navigation is not an authorization boundary; server checks and database policies enforce role permissions.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/PRODUCT_SPEC.md](docs/PRODUCT_SPEC.md), and [docs/API_CONTRACT.md](docs/API_CONTRACT.md) for implementation details.

## Environment and secrets

- Keep local credentials in `.env.local`; never commit that file.
- Never expose `SUPABASE_SERVICE_ROLE_KEY`, `CRON_SECRET`, or other server-only secrets through a `NEXT_PUBLIC_*` variable.
- Use separate Supabase projects and credentials for development and production.

## Repository lineage

This is the Next.js/Supabase MyQuiz implementation. It is separate from the older Flask/JSON MEC CEE applications and the Cloudflare Worker prototype. Do not transfer database data or migrations between those codebases without confirming their schemas and migration histories.

## Runtime verification (18 December 2026)

A clean checkout was installed in a temporary audit directory on Windows using `npm ci`. The repository's `npm run check` command completed successfully:

- TypeScript type-check: passed.
- ESLint: passed.
- Vitest: 51 tests passed across 2 test files.
- Next.js production build: passed; the application routes were generated successfully.

The separate foundation-test suite and browser end-to-end suite were not included in the main `npm run check` pipeline.
- The separate `npm run test:foundation` command was also attempted, but currently fails because its configured file `tests/foundation.test.mjs` is absent. The Playwright end-to-end suite was not run.
 Supabase-backed workflows were not tested against a live project, and no production database or credentials were used. The existing login preview above is a repository asset; this verification did not replace it with a newly captured browser screenshot.
