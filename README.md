# Waffle Bay POS

A restaurant point-of-sale and kitchen workflow application designed for small food-service businesses.

Built with **Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Supabase**.

## Product overview

Waffle Bay brings order taking, kitchen preparation, payment and store administration into one application. The documented workflow is:

1. Take a dine-in or takeaway order, including item modifiers.
2. Send a kitchen order ticket (KOT) and track preparation status.
3. Record payment and produce the bill.
4. Review products, sales, ledgers and shift reports as an authorized manager.

See the [user guide](USER_GUIDE.md) for staff roles and detailed operational workflows. This is a description of the intended application; individual workflows require end-to-end validation.

## Engineering overview

| Area | Implementation |
| --- | --- |
| Web | Next.js App Router, React 19, TypeScript |
| Data and authentication | Supabase, Supabase SSR |
| Client data and state | Dexie, Zustand |
| Forms and validation | React Hook Form, Zod |
| Reports | Recharts, spreadsheet export via XLSX |

| Folder | Responsibility |
| --- | --- |
| `src/app/` | Application routes |
| `src/components/` | Shared interface and feature components |
| `src/lib/`, `src/services/` | Integration and application utilities |
| `src/stores/`, `src/types/` | State and TypeScript models |
| `supabase/migrations/`, `supabase/seed.sql` | Database lifecycle |

## Local development

Use a supported Node.js release compatible with Next.js 16 and the lockfile. Create an isolated Supabase development project; never use live customer data.

```bash
npm ci
```

Create `.env.local` with the public Supabase project URL and anonymous/publishable legacy key consumed by the current application clients:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
```

Before opening the application, review the SQL migrations and optional seed script under `supabase/`, and apply them to the isolated database in the documented order. Check role policies and seed contents before doing so. Do not commit actual environment values or privileged keys.

```bash
npm run dev
npm run typecheck
npm run build
```

Open [localhost:3000](http://localhost:3000). The current lint script still uses `next lint`, which is incompatible with Next.js 16; run the configured ESLint CLI directly after dependency installation (`npx eslint .`) and migrate the package script in a separate code change.

## Demo and verification

The previously listed public deployment is not currently available. A replacement link and real, sanitized screenshots can be added after the deployment is restored.

- [ ] Clean install, lint, typecheck and production build
- [ ] Order → kitchen → payment → receipt workflow
- [ ] Role isolation, stock and payment consistency
- [ ] Touch layout, keyboard navigation and responsive checks

> Development status: repository structure and scripts are documented here. A clean build, full workflow test, accessibility audit and production deployment verification are still required.
