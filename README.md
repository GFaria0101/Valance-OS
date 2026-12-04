# Valance OS

**English** · [Português (Brasil)](README.pt-BR.md)

A sales and customer relationship platform for kiosks. It brings scheduling, contact assignment, sales, reporting, and team management together in a responsive interface.

## Architecture

- **Frontend:** JavaScript, Vite, HTML, and CSS with Lucide icons and local fonts.
- **Authentication and data:** Supabase Auth and PostgreSQL, with row-level security (RLS) by organization, kiosk, and user.
- **Backend:** Netlify Functions for invitations, access administration, and data import.
- **Shared updates:** Supabase Realtime invalidates queries when authorized records change.
- **Exports:** CSV and Excel `.xlsx`.
- **Tests:** Node.js, PostgreSQL/PGlite, and Playwright UI tests.

The demo and authenticated app run in separate modes. Production never uses demo records or demo login.

## Authenticated features

- Email and password login, invitations, and account recovery.
- Administrators see kiosks in their own company. Managers are limited to their own kiosk, and salespeople to authorized data in their assigned accounts.
- Customer records, schedules, and manually recorded interactions.
- Task generation and transactional assignment among salespeople at the same kiosk.
- Exclusion from new outreach for customers who requested no further contact.
- Monthly goals for kiosks and salespeople.
- Gross sales before discounts, returns tracked separately, and a 364-day comparison.
- Reports by salesperson, schedule, day, and kiosk, including attribution to the last eligible contact within 15 days.
- Dedo Duro with preferred contacts, Gotas, and actual totals.
- Search, WhatsApp conversation links, and a clock with a time-of-day greeting.
- Server-validated CSV imports for customers and sales, committed atomically in the database.
- Audit trails and account deactivation that preserves history.

WhatsApp interactions are confirmed manually. Opening a conversation does not prove a message was sent, delivered, or read.

## Deployment status

The repository includes backend code, migrations, and Netlify configuration. **It does not automatically create a Supabase project or a Netlify site.** Deploying requires configuring both services, applying the migration, creating an administrator, and validating the real environment.

The official Presence API is not integrated. The available path is to import CSV files in the documented format. Connected users receive internal updates once the import is confirmed; this is not an automatic point-of-sale (POS) query.

The reserved integration endpoint reports that it is blocked until an official adapter exists. It does not schedule jobs, import data automatically, or change records. Backups, SMTP, the domain, and restore tests must be configured on the owner's infrastructure.

Sales channels and dated return history depend on source data. The app does not fill missing values with fabricated proportions.

## Run the demo

Requires Node.js 22.12+ and npm.

```bash
npm ci
npm run dev:demo
```

The demo uses fictional data and local storage. It never uses real accounts or data. To build it:

```bash
npm run build:demo
```

## Set up the authenticated app

1. Create the projects in the owning account and follow the [deployment guide](docs/deploy.md).
2. Apply the [database migration](supabase/migrations/202610250001_initial.sql).
3. Invite the first administrator in Supabase Auth and run the [reviewed bootstrap](supabase/bootstrap.sql).
4. Set the public frontend variables and server-only secrets described in [.env.example](.env.example).
5. Configure SMTP and invitation and recovery URLs.
6. Deploy with Netlify and verify permissions, invitations, imports, and Realtime against the target environment.

```bash
npm run dev
npm run build
```

Production builds require `VITE_APP_MODE=production`, `VITE_SUPABASE_URL`, and `VITE_SUPABASE_ANON_KEY`; the build fails if required values are missing. Never put the administrative key in a `VITE_` variable.

Vite serves the frontend locally. Administrative operations require Netlify Functions, available through `netlify dev` or the test environment.

## Import data

See the [CSV file format](docs/importacao.md). An administrator or manager can download templates in the app, register salesperson codes from the POS, and import the files into an authorized kiosk.

The app matches customers and sales by external ID within each kiosk. Reimporting updates the record instead of creating another sale. The entire batch is rolled back if any record is invalid.

Customer assignment is recalculated from the most recent valid purchase at the same kiosk. Operational rules and source-data limitations are described in [Database](supabase/README.md).

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev:demo` | Local demo with fictional data |
| `npm run dev` | Frontend connected to the configured Supabase project |
| `npm test` | Database, permission, function, and business-rule tests |
| `npm run test:ui` | Production UI against simulated services |
| `npm run build` | Production build with configuration validation |
| `npm run build:demo` | Explicit demo build |
| `npm run preview` | Preview a local build |

UI tests use Chromium at `/usr/bin/chromium` or the path set in `CHROMIUM_PATH`. Tests produce a separate build with fictional configuration and neither publish files nor contact a remote project.

## Structure

```text
src/
  main.js                 Safe selection of the execution mode
  production-app.js       Authenticated interface and live operations
  app-config.js           Public configuration validation
  import-csv.js           CSV parsing
  demo-app.js             Standalone demo
  features.js             Demo features
  header-tools.js         Search, phone, and greeting rules
  export.js               CSV and Excel exports
netlify/functions/        Authenticated API and integration code
supabase/                 Migrations, bootstrap, and access rules
tests/                    Data, function, and security tests
scripts/                  Build validation and UI tests
docs/                     Deployment and import documentation
```

## Validation and operations

Local tests cover company and kiosk isolation, blocked anonymous access, protected functions, atomic assignment, idempotent imports, deactivation, sale attribution, and data isolation between sessions.

Test against real Supabase and Netlify environments before release to validate Auth, emails, PostgREST, Realtime, runtime schedules, and infrastructure configuration. See the [deployment checklist](docs/deploy.md) before granting team access.
