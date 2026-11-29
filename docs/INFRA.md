# Infrastructure

What the app needs to run. On AWS this file is the DevOps deployment request: each heading below is a field on the DSD form, in the same order, so copy each answer into the field of the same name.

## About this app

- Tier (AIGOV):
- AIGOV ticket:
- Runs on: Vercel | AWS

## Summary of the project

What it does, who uses it, and why it is worth having:

## Application Name

## Squad

## Owner After Go-Live

## Repository and Branch

- Repository: https://github.com/<org>/<app-name>
- Production: `main`
- Staging: `develop`

## Use Backend?

Yes. The app is one Next.js application: front end and back end deploy together.

## Use Frontend?

Yes, the same application.

## Use Database? If Yes, Provide MySQL or Postgres Version and Approx Size

- Database: yes | no
- Engine and version: PostgreSQL,
- Approx size:

## If Use Database, Any Migration Script? Share Details

- Migration command:
- Tested against a plain Postgres: yes | no

## Security Sign-Off JIRA

The AIGOV Security Review sub-task, filled in when Security approves:

## App Name and Dockerfile Detail

(AWS only. Repeat for each application.)

- App name:
- Dockerfile path:
- Address name, for example `orders`: becomes `orders.staging.aspireapp.com` and `orders.aspireapp.com`

## Public or Internal?

internal | public

## Use Crons? If Yes, Share All Crons

| Name | Path | Schedule |
| ---- | ---- | -------- |

## Settings and Secrets (.env.example)

Names are listed in `.env.example`. Values go to DevOps as a one-time link through SnapKey or 1Password, never in this file, the ticket or chat.

## Resource and Limits of CPU and Memory

(AWS only.) Default: 500m CPU and 512Mi memory, up to 1 vCPU and 1Gi.

- Needs more? What, and why:

## Any Additional AWS Service Access Needed?

(AWS only.) Service and access, for example S3 read and write:

## Existing data

Not a field on the form. If any data moves across, put this in the Summary.

- What moves across, and when:
