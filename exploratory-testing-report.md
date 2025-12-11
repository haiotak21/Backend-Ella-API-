# Exploratory Testing Report

## Session Notes

- Goal: exercise Users/Products/Transactions API for data consistency and validation gaps.
- Environment: local execution blocked because Docker is not available on this machine (`docker` command missing). Database and API could not be started; findings are from static code review.
- Build context: added manual migration `src/migrations/1733740000000-init-schema.ts` to bootstrap schema once PostgreSQL is available. Code fixes applied to product update and transaction stock handling.

## Issues Found

### 1) Duplicate email accepted with fake user (Critical)

- Area: `UsersService.create`
- Steps (once API is running):
  1. POST `/users` with `{ "name": "Ann", "email": "ann@example.com" }`.
  2. Repeat the same request.
- Expected: HTTP 409 Conflict with message like "Email already exists".
- Actual (per code path): catches unique-constraint error and returns 201 with fabricated data `{ id: 0, ...dto, transactions: [] }`, hiding the collision and leaving DB unchanged.
- Impact: client believes user exists; downstream flows will fail because no persisted user.

### 2) Email not validated for format (Low)

- Area: `CreateUserDto`
- Steps: POST `/users` with `{ "name": "Bob", "email": "not-an-email" }`.
- Expected: 400 Bad Request with validation error for email format.
- Actual: DTO only checks presence; any string accepted. Bad data propagates to DB.

### 3) Migration/run prerequisite (Info)

- Before fixes, repository lacked migration files, so schema creation failed. Added `src/migrations/1733740000000-init-schema.ts`; ensure `npm run build` before `docker compose up` so compiled migrations exist in `dist/`.

## Retest Plan

- After Docker/Desktop is available, start DB (`docker compose -f docker-compose.dev.yml up -d`), run migrations (`npm run migration:run`), start API (`docker compose up -d --build`), then re-run the steps above to confirm behavior and log actual responses.
