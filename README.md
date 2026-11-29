# Vibe app template

Starting point for an Aspire vibe app. It holds the structure and the documents the standards require, and no application code.

## How to build

1. Open this repository in Claude Code.
2. Say what you want to build, for example "build a dashboard of open escalations by team".
3. Claude asks a few questions, shows you a plan, and builds the app once you agree.

The Vibe Builder Kit plugin loads automatically when you trust the folder.

## Run it locally

Once Claude has built the app. You need Docker Desktop and Node 24.

```bash
npx supabase start                      # a local database
npx supabase db reset                   # applies the migrations and test data
psql postgresql://postgres:postgres@127.0.0.1:54322/postgres -c "alter role app_user password 'local'"
```

Create `.env.local`:

```
APP_ENV=local
APP_URL=http://localhost:3000
DATABASE_URL=postgresql://app_user:local@127.0.0.1:54322/postgres
BOOTSTRAP_ADMIN_EMAIL=you@aspireapp.com
DEV_LOGIN=true
```

Then `npm run dev`, and open `http://localhost:3000/auth/dev` to sign in as the local admin. Google sign in is set up by the AI Squad when the app is deployed.

## Standards

The app follows the vibe app standards in the Application Security space: GitHub, Language, Repo Structure, Deployment, Google SSO, RBAC, Audit Log, Rate Limit and Security Headers.
