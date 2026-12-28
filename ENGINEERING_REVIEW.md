# Engineering Review

Date: 2026-12-26

## Changes made in this branch

- Corrected the PostgreSQL Compose port mapping: host port 6000 now maps to the container's standard port 5432.
- Updated the backend container to connect to PostgreSQL on the internal Docker network at port 5432.
- Removed hard-coded database and JWT credentials from Compose and made them required environment substitutions.
- Bound the local database port to loopback rather than exposing it on every network interface.
- Added a root `.env.example` for Compose variables.

## Remaining security work

1. **Authentication lifetime:** the current auth service issues a one-day access JWT and does not expose a refresh/revocation flow. Consider short-lived access tokens and refresh-token rotation.
2. **Upload safety:** inspect the upload module for file-signature validation, size limits, generated filenames, and storage outside the public web root.
3. **Authorization:** review every seller, courier, order, payment, and upload route for role and ownership checks. Authentication alone is not authorization.
4. **Compose production profile:** use a production Compose profile or deployment configuration with non-development mode, private networks, and secrets managed outside source control.
5. **Environment files:** copy the root `.env.example` to `.env` and never commit the real file.

## Performance and architecture

- Preserve the existing module-per-domain structure.
- Add pagination to products, orders, notifications, and search endpoints.
- Verify indexes for common product/category/order filters using query plans.
- Avoid loading full product or order collections into memory.
- Keep controllers thin and put business rules in module services/repositories.

## Validation status

Compose syntax, container startup, migrations, tests, and frontend build were not executed in this review. Run `docker compose config`, then a clean local startup and the backend/frontend test commands before merge.
