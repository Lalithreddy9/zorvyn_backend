# Zorvyn Finance Dashboard Backend

A secure and scalable backend for a finance data processing and access control system. The project is built with Node.js, Express, TypeScript, Prisma, PostgreSQL, and Redis, with a layered structure that separates routing, controllers, services, validation, and infrastructure concerns.

## Features

- Layered architecture with routes, controllers, services, validators, and config modules
- Session-based authentication using `express-session`
- Role-based access control for `ADMIN`, `ANALYST`, and `VIEWER`
- Financial record CRUD with soft delete support
- Dashboard analytics for totals, category breakdowns, trends, and recent activity
- Pagination and filtering for record listing
- Security middleware with `helmet`, `cors`, and Redis-backed rate limiting
- Logging with `morgan` and `winston`
- Docker support for containerized deployment
- GitHub Actions workflow for build and deployment automation

## Tech Stack

- Node.js
- Express
- TypeScript
- Prisma
- PostgreSQL
- Redis
- Zod
- Docker
- GitHub Actions

## Project Structure

```text
.
|-- .github/workflows/
|-- prisma/
|-- src/
|   |-- config/
|   |-- controllers/
|   |-- middlewares/
|   |-- routes/
|   |-- services/
|   |-- types/
|   |-- utils/
|   `-- validators/
|-- .env.example
|-- docker-compose.yml
|-- Dockerfile
|-- package.json
|-- prisma.config.ts
`-- zorvyn.postman_collection.json
```

## Environment Variables

Copy `.env.example` to `.env` and update the values for your environment.

```env
DATABASE_URL="postgresql://postgres:your_password@localhost:5432/zorvyn"
SESSION_SECRET="your-session-secret"
PORT=5009
NODE_ENV="development"
REDIS_URL="redis://localhost:6379"
```

## Local Development

Prerequisites:

- Node.js installed
- PostgreSQL running
- Redis running

Steps:

1. Install dependencies:

```bash
npm install
```

2. Generate the Prisma client:

```bash
npx prisma generate
```

3. Push the schema to the database:

```bash
npx prisma db push
```

4. Start the development server:

```bash
npm run dev
```

The API will run at `http://localhost:5009`.

## Docker

Build and run with Docker Compose:

```bash
docker compose up -d --build
```

## API Overview

### Auth

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/me`

### Records

- `GET /api/records`
- `POST /api/records`
- `PUT /api/records/:id`
- `DELETE /api/records/:id`

### Dashboard

- `GET /api/dashboard/summary`
- `GET /api/dashboard/categories`
- `GET /api/dashboard/trends`
- `GET /api/dashboard/recent`

### Users

- `GET /api/users`
- `PATCH /api/users/:id/status`
- `PATCH /api/users/:id/role`

### System

- `GET /`
- `GET /health`

The included Postman collection is available in [zorvyn.postman_collection.json](./zorvyn.postman_collection.json).

## Admin Role

To promote a user to admin in PostgreSQL:

```sql
UPDATE users
SET role = 'ADMIN'
WHERE email = 'your-email@example.com';
```

## Notes

- This project uses session cookies, not bearer-token authentication.
- Local PostgreSQL connections usually should not force SSL.
- Redis is required for rate limiting.

## Author

**Lalit**
