# ugc-status

Uptime monitor for https://ugcpromptbox.vercel.app.

- `ping` runs every 10 minutes against `/api/health`.
- `deep` runs hourly against `/api/health/deep` (database and worker check-in).

A failed run emails the owner through GitHub Actions notifications.
Public repo so the schedules do not spend private-repo minutes.
Note: GitHub can disable scheduled workflows after 60 days without repo activity; any commit re-enables them.
