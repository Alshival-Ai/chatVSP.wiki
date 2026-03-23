# E2E Test Accounts

Playwright E2E tests provision users in `web/tests/e2e/global-setup.ts` using
credentials from `web/tests/e2e/constants.ts`.

## Seeded Accounts

- Primary admin: `admin_user@example.com` / `TestPassword123!`
- Secondary admin: `admin2_user@example.com` / `TestPassword123!`
- Demo admin: `admin@demo.com` / `s3cure123`
- Worker users: `worker{0..7}@example.com` / `WorkerPassword123!`

## Notes

- During setup, users are created idempotently via `/api/auth/register`.
- `admin2_user@example.com` and `admin@demo.com` are promoted to admin via
  `/api/manage/set-user-role`.
- Existing non-fresh databases may require manual role correction if another
  account was historically created first.
