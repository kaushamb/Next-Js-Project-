# Team RBAC Management — Next.js, Prisma & PostgreSQL

A full-stack team management app with role-based access control (RBAC), built with the Next.js App Router, Prisma ORM and PostgreSQL. The app lives in the [`team-rbac-management/`](./team-rbac-management) folder.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

## Features

- **Authentication:** register, log in, log out and fetch the current user, using JWTs and bcrypt-hashed passwords.
- **Role-based access control** with four roles: `ADMIN`, `MANAGER`, `USER` and `GUEST`.
- **Teams:** users can be assigned to teams, each with a unique name and code.
- **User management API:** list users, change a user's role, and assign a user to a team.
- **Route groups** for auth pages (`/login`, `/register`) and the main app, with a shared auth provider.
- **Database seeding** script for quick local setup.

## API routes

| Route | Purpose |
| --- | --- |
| `POST /api/auth/register` | Create an account |
| `POST /api/auth/login` | Log in |
| `POST /api/auth/logout` | Log out |
| `GET /api/auth/me` | Current user |
| `GET /api/user` | List users |
| `/api/user/[userid]/role` | Update a user's role |
| `/api/user/[userid]/team` | Assign a user to a team |
| `GET /api/health` | Health check |

## Data model

- **User:** id, email (unique), password, name, role (default `USER`), optional team, timestamps.
- **Team:** id, name (unique), description, code (unique), members, timestamps.

## Getting started

```bash
cd team-rbac-management
npm install
```

Create a `.env` file:

```env
DATABASE_URL=postgresql://<user>:<password>@localhost:5432/<database>
JWT_SECRET_KEY=<a long random secret>
```

Set up the database and start the app:

```bash
npm run db:generate   # generate the Prisma client
npm run db:push       # create tables
npm run db:seed       # optional: seed sample data
npm run dev
```

Open http://localhost:3000.

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Prisma 7 · PostgreSQL · JWT · bcryptjs · Tailwind CSS 4

---

Built by [Kaushamb Tiwari](https://github.com/kaushamb) · [LinkedIn](https://www.linkedin.com/in/kaushamb-tiwari-167004129/)
