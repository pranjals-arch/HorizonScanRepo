@AGENTS.md

# App

Built with the Vibe Builder Kit to Aspire's vibe app standards. For any build work, use the `vibe-builder-kit:build` skill.

## About this app

Filled in by the build skill from `docs/SPEC.md`.

- Purpose:
- Owning team and named owner:
- Tier (AIGOV):
- Data classification:
- Runs on: Vercel

## Where things live

| Path | Holds |
| --- | --- |
| `src/app/` | Routing and the interface each route renders. Nothing else. |
| `src/lib/` | All data access and all authorisation logic. |
| `src/lib/auth/` | Sign in, session and role checks. |
| `src/components/` | Shared interface components. |
| `src/proxy.ts` | Sets the page Content Security Policy. |
| `supabase/migrations/` | Schema migrations. `supabase/seed.sql` holds synthetic test data. |
| `tests/` | Automated tests. |
| `docs/` | `SPEC.md`, `DECISIONS.md`, `INFRA.md`, `CREDENTIAL_REQUEST.md`. |

## Never

1. Create a database client anywhere outside `src/lib/`.
2. Place data access or authorisation logic inside `src/app/`, including in private folders.
3. Implement sign in, session or role checks anywhere outside `src/lib/auth/`.
4. Expose a database address or credential to the browser, including through any `NEXT_PUBLIC_` variable.
5. Use the service role key or the project owner role.
6. Enable the Supabase Data API.
7. Add a route or server action without an authorisation check as its first statement.
8. Place roles in the session.
9. Write a real credential into any file.

## Always

- TypeScript strict, Next.js App Router, Node LTS, npm.
- Every route and server action checks the permission it needs as its first statement.
- Schema changes go in a new migration file. Grant privileges explicitly to `app_user`. On Supabase, revoke everything from `anon` and `authenticated`.
- Record each decision in `docs/DECISIONS.md` with date, decision, reason and rejected alternatives.
