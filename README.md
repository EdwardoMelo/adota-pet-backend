# AdotaPet Backend

NestJS API for pet adoption, shelters, citizens, and appointments.

## Screenshot

TODO: add a screenshot or API overview image if you want one on the repo page.

## Features

- Auth and role checks for citizen, shelter-admin, and super-admin users
- Prisma models for shelters, citizens, and related records
- Email sending through SMTP
- Production deploy script over SSH

## Tech Stack

- NestJS 11, TypeScript
- Prisma 6 with MySQL
- Nodemailer
- Jest

## Getting Started

```bash
npm install
npm run prisma:generate
npx prisma migrate deploy
npm run start:dev
```

Copy `.env.example` to `.env`. The schema uses MySQL even though the example `DATABASE_URL` is written as a PostgreSQL URL.

Required values from `.env.example`:

- `DATABASE_URL`
- `EMAIL_SERVICE_HOST`
- `EMAIL_SERVICE_USER`
- `EMAIL_SERVICE_PASSWORD`

Optional values include `PORT`, `APP_PUBLIC_LOGIN_URL`, and the `VPS_*` deploy variables.

The API defaults to `http://localhost:3000`.

## Tests

```bash
npm test
npm run test:e2e
```

The current unit and e2e files are Nest starter checks and do not cover the adoption modules.

## Project Status

This API is the backend for `adota-pet-frontend`.
