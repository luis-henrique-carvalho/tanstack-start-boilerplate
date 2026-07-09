# 🚀 TanStack Start Boilerplate

A premium, production-ready full-stack React starter template built on top of **TanStack Start**, featuring modern authentication, database migrations, styling, backgrounds jobs, and a comprehensive test suite.

## 🛠️ Tech Stack

- **Framework:** [TanStack Start](https://tanstack.com/start) (React 19, SSR, Server Functions, File-based Router & Query)
- **Authentication:** [Better Auth](https://www.better-auth.com/) (Sign In, Sign Up, OTP, Password Reset, and Drizzle adapter)
- **Database / ORM:** [Drizzle ORM](https://orm.drizzle.team/) with **PostgreSQL** (`pg`)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/) & [Shadcn UI](https://ui.shadcn.com/)
- **Background Jobs:** [Inngest](https://www.inngest.com/) (Event-driven queues and serverless background tasks)
- **Testing:** [Vitest](https://vitest.dev/) (Unit & browser testing with Playwright & React Testing Library)
- **Formatting & Linting:** [Prettier](https://prettier.io/) & [ESLint](https://eslint.org/)

---

## 🚀 Getting Started

### 1. Prerequisites

Make sure you have **Node.js (v20+)** and a running **PostgreSQL** instance.

### 2. Clone & Install Dependencies

```bash
# Install packages
npm install
```

### 3. Environment Setup

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

Generate the `BETTER_AUTH_SECRET`:

```bash
npx @better-auth/cli secret
```

Then, configure the `DATABASE_URL` in `.env.local` to point to your PostgreSQL database.

### 4. Database Setup

To push your initial Drizzle schema to the database:

```bash
npm run db:push
```

### 5. Running the Application

Start the local development server:

```bash
npm run dev
```

The application will be running at [http://localhost:3000](http://localhost:3000).

### 6. Background Jobs (Inngest)

To run and debug Inngest functions locally, start the Inngest Dev Server:

```bash
npx inngest-cli@latest dev
```

This runs the dev client dashboard at [http://localhost:8288](http://localhost:8288).

---

## 🧪 Testing

This boilerplate features a robust testing setup with Node and Browser runners.

To run the full test suite:
```bash
npm run test
```

### Individual Test Commands:
- **Node Tests only:** `npm run test:node` (services, repository integration, DTO validation)
- **Browser Tests only:** `npm run test:browser` (components, UI behaviors in a headless browser via Playwright)
- **Watch mode:** `npm run test:watch`

To run integration tests that require a database, spin up the test container:
```bash
# Start test database
npm run db:test:up

# Run tests
npm run test:integration

# Stop test database
npm run db:test:down
```

---

## 📁 Project Structure

```text
├── docs/                      # Architectural documents, PRDs, and Epics
├── drizzle/                   # Drizzle migrations and schemas
├── openspec/                  # Spec-driven development change tracking (OpenSpec)
├── public/                    # Static assets
├── scripts/                   # Utility scripts (e.g. creating test users)
└── src/
    ├── components/            # Reusable UI elements (Shadcn)
    ├── lib/                   # General utilities, auth configuration, and helpers
    ├── modules/               # Domain-driven feature directories (Auth, Dashboard, Tasks, Users)
    ├── routes/                # File-based TanStack Start routes
    ├── styles/                # Tailwind v4 theme and style setups
    ├── test-utils/            # Testing helpers (DB setups, mock cookies)
    └── routeTree.gen.ts       # Auto-generated TanStack router routes
```

---

## 🛠️ Useful Scripts

| Script | Description |
|---|---|
| `npm run dev` | Starts Vite dev server for TanStack Start |
| `npm run build` | Builds production bundle |
| `npm run lint` | Lints code using ESLint |
| `npm run format` | Formats code with Prettier |
| `npm run db:generate` | Generates Drizzle migration files |
| `npm run db:migrate` | Runs Drizzle migrations on the DB |
| `npm run db:studio` | Opens Drizzle Studio database editor |
| `npm run seed:users` | Seeds development database with test users |

---

## 📝 Learn More

- Learn more about [TanStack Start](https://tanstack.com/start).
- Refer to [Better Auth](https://www.better-auth.com/docs) for auth configuration details.
- Read through the [docs/ARQUITECTURE.md](docs/ARQUITECTURE.md) file inside the project for architectural patterns.
