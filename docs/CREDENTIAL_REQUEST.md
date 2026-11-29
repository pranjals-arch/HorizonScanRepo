# Credential request

One row per credential the application needs. No values, ever.

| Credential | Used for | Narrowest scope | Environments | Where it is held | Issued by |
| --- | --- | --- | --- | --- | --- |
| Google OAuth client | Staff sign in | Internal consent screen, this app's callback only | staging, production | Platform secret store | AI Squad |
| `DATABASE_URL` | App database | `app_user` role on this app's database | staging, production | Platform secret store | AI Squad |
