# Contributing to GDG Hub

Thank you for contributing to **GDG Hub**! These guidelines keep parallel frontend and backend work predictable, secure, and easy to integrate.

## 1. Team Workflow

1. **Synchronize with `main`**:
   ```bash
   git checkout main
   git pull origin main
   ```
2. **Create a focused branch** from `main`.
3. **Implement one coherent change** (avoid mixing unrelated features or refactors).
4. **Run relevant checks** (linting, type checking, tests, build — once configured in `package.json`).
5. **Commit** using the agreed convention.
6. **Push and open a Pull Request** using `.github/pull_request_template.md`.
7. **Request review** from the appropriate teammate (e.g., FE for UI, BE for API/DB/RLS).
8. **Address review feedback** cleanly.
9. **Merge** only after required checks pass and approvals are granted.

> **Trivial documentation changes** (e.g., fixing typos or clarifying README steps) do not require meetings or heavy process—just a clean PR and a quick review.

## 2. Branch Naming Conventions

Use lowercase, hyphen-separated names with a clear prefix:
- `feat/<short-description>` — new features (e.g., `feat/apply-form`, `feat/course-materials`)
- `fix/<short-description>` — bug fixes (e.g., `fix/attendance-percentage`)
- `docs/<short-description>` — documentation updates (e.g., `docs/backend-contract`)
- `chore/<short-description>` — tooling, CI, config (e.g., `chore/eslint-setup`)
- `db/<short-description>` — database migrations or RLS updates (e.g., `db/initial-schema`)

## 3. Commit Message Conventions

Use [Conventional Commits](https://www.conventionalcommits.org/) style:
```text
<type>(<scope>): <short summary>
```
Examples:
- `feat(auth): add application submission route handler`
- `fix(lms): handle zero-divisor in attendance percentage`
- `docs(contributing): clarify migration workflow`
- `chore(ci): add repository hygiene checks`

## 4. Pull Requests & Code Review

- Keep PRs small and focused on a single task.
- Fill out all sections of `.github/pull_request_template.md`.
- **Required checks before requesting review**:
  - No secrets, `.env` files, build artifacts, or real student data included.
  - All configured CI/local checks pass.
  - Documentation is updated if behavior, APIs, or env vars changed.
- **Security-sensitive changes** (auth, RLS policies, role checks, storage policies, `SUPABASE_SECRET_KEY` usage) **must** receive explicit human review from a backend/security owner.

## 5. Handling Merge Conflicts & Shared Files

- **Sync frequently** with `main` to keep conflicts small:
  ```bash
  git fetch origin
  git rebase origin/main   # or git merge origin/main
  ```
- **Shared files** (e.g., `package.json`, `SRS.md`, `docs/backend-contract.md`, shared TypeScript types, layout/navigation files):
  - Coordinate with teammates before making sweeping edits to shared files.
  - Keep changes to shared files minimal and isolated to your task.
- Never force-push to `main` or shared branches.

## 6. Engineering Standards

- **Database Migrations**: All schema and RLS changes must be placed in `supabase/migrations/`. Never modify schema manually in production/staging without a migration.
- **RLS & Authorization**: Every table must have RLS enabled. Route Handlers must also verify the signed-in user, role, and ownership, and validate inputs with Zod.
- **Environment Variables & Secrets**: Never commit `.env*` files, API keys, or `SUPABASE_SECRET_KEY`. Never expose `SUPABASE_SECRET_KEY` with a `NEXT_PUBLIC_` prefix.
- **API Contracts & Shared Types**: Update `docs/backend-contract.md` and shared TypeScript types when API request/response shapes change.
- **Error Handling & Validation**: Validate all external inputs with Zod and return consistent, safe error responses (no stack traces or internal secrets leaked).
- **Testing**: Add or update tests for behavioral changes, especially RLS/permission boundaries and core LMS/Auth flows.
- **No Real User Data**: Never commit real student names, emails, phone numbers, or submissions in seed files, tests, or examples.

## 7. Architectural Decisions

Significant architectural or technical decisions must be recorded in [docs/ARCHITECTURE_DECISIONS.md](file:///home/nahom/Projects/work/gdg/gdg-hub/docs/ARCHITECTURE_DECISIONS.md) following the ADR format.
