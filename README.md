# GDG Hub

GDG Hub is the unified web platform for the **GDG AASTU** chapter, consisting of two main sections:
1. **History**: A public record of past chapter members and projects (no login required).
2. **LMS**: A learning management system for current students, mentors, and leads (materials, assignments, submissions, grades, announcements, and attendance).

> **Note:** This repository is currently in the initial setup phase. The Next.js application and `supabase/migrations/` have not been initialized yet.

## Technology Stack

As defined in [SRS.md](file:///home/nahom/Projects/work/gdg/gdg-hub/SRS.md):
- **Framework**: Next.js (App Router), React, TypeScript
- **Styling**: Tailwind CSS
- **Backend & Database**: Next.js Route Handlers (`/api`), Supabase (PostgreSQL, Auth, Storage, Row Level Security)
- **Validation**: Zod
- **Deployment**: Vercel

## Prerequisites

- **Node.js** (LTS recommended) and **npm** (or the package manager chosen when initializing Next.js)
- **Git**
- **Supabase CLI** (for local database and migration management)
- Access to the development Supabase project (configured via environment variables)

## Local Development Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd gdg-hub
   ```

2. **Install dependencies** *(once `package.json` is initialized)*:
   Use the package manager matching the repository's lockfile (e.g., `npm install`, `pnpm install`, or `yarn install`).

3. **Configure environment variables:**
   Create a `.env.local` file in the project root (never commit this file). Use the following placeholders:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
   SUPABASE_SECRET_KEY=your_supabase_secret_key
   NEXT_PUBLIC_SITE_URL=http://localhost:3000
   ```
   - `SUPABASE_SECRET_KEY` is for server-side use only (e.g., invites) and must **never** be prefixed with `NEXT_PUBLIC_`.

4. **Start the development server** *(once Next.js is initialized)*:
   Check `package.json` for the exact scripts configured in the project.

## Database Migration Workflow

- All database schema and RLS policy changes **must** live in `supabase/migrations/`.
- Do not make manual schema changes directly in the Supabase dashboard without capturing them in a migration file.
- Every table must have Row Level Security (RLS) enabled with explicit policies matching [SRS.md](file:///home/nahom/Projects/work/gdg/gdg-hub/SRS.md).

## Contribution Workflow

Please read [CONTRIBUTING.md](file:///home/nahom/Projects/work/gdg/gdg-hub/CONTRIBUTING.md) before making changes. In short:
1. Sync with `main` and create a focused branch.
2. Make one coherent change and run relevant checks.
3. Open a Pull Request using the PR template and request review.

## Important Documentation

- [SRS.md](file:///home/nahom/Projects/work/gdg/gdg-hub/SRS.md) — Software Requirements Specification (source of truth for product & architecture)
- [CONTRIBUTING.md](file:///home/nahom/Projects/work/gdg/gdg-hub/CONTRIBUTING.md) — Branching, commits, PRs, and engineering standards
- [AGENTS.md](file:///home/nahom/Projects/work/gdg/gdg-hub/AGENTS.md) — Instructions for AI coding agents
- [docs/AI_USAGE_POLICY.md](file:///home/nahom/Projects/work/gdg/gdg-hub/docs/AI_USAGE_POLICY.md) — Acceptable AI-assisted development practices
- [docs/ARCHITECTURE_DECISIONS.md](file:///home/nahom/Projects/work/gdg/gdg-hub/docs/ARCHITECTURE_DECISIONS.md) — Architectural Decision Records (ADRs)
- [docs/backend-contract.md](file:///home/nahom/Projects/work/gdg/gdg-hub/docs/backend-contract.md) — Backend technical contract (Draft)
- [docs/GITHUB_SETTINGS_CHECKLIST.md](file:///home/nahom/Projects/work/gdg/gdg-hub/docs/GITHUB_SETTINGS_CHECKLIST.md) — Repository administrator configuration checklist
