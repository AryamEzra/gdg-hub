# GitHub Repository Settings Checklist

This document clarifies what is enforced automatically by repository files, what relies on contributor discipline, and what **must** be configured by a GitHub repository administrator.

---

## 1. Enforced by Repository Files / CI
- **Ignore rules**: `.gitignore` prevents accidental staging of `.env*`, `node_modules/`, `.next/`, and build artifacts.
- **Automated hygiene checks** (`.github/workflows/ci.yml`):
  - Blocks committed `.env` files.
  - Blocks `NEXT_PUBLIC_SUPABASE_SECRET_KEY`.
  - Blocks unresolved merge conflict markers.
- **Conditional Next.js checks** (`.github/workflows/ci.yml`):
  - Automatically runs `lint`, `typecheck`, `test`, and `build` (when defined) once `package.json` is added.
- **Templates**: `.github/pull_request_template.md` and `.github/ISSUE_TEMPLATE/` standardize PRs and issues.

## 2. Documented (Relies on Contributor Compliance)
- Branch naming (`feat/`, `fix/`, `docs/`, `chore/`, `db/`) and Conventional Commits (`CONTRIBUTING.md`).
- Keeping PRs focused and coordinating edits to shared files (`CONTRIBUTING.md`).
- AI usage boundaries and human review of AI-generated code (`AGENTS.md`, `docs/AI_USAGE_POLICY.md`).
- Recording significant architectural decisions in `docs/ARCHITECTURE_DECISIONS.md`.
- Keeping all schema changes in `supabase/migrations/` and never using real student data.

## 3. Requires GitHub Administrator Configuration
> **Note:** None of the following are active until an administrator configures them in **GitHub → Settings → Branches**.

### Branch Protection Rules for `main`
- [ ] **Require a pull request before merging**
  - [ ] Require approvals (recommended: at least **1** approval)
  - [ ] Dismiss stale pull request approvals when new commits are pushed
  - [ ] Require review from Code Owners (once `.github/CODEOWNERS` is populated with real handles)
- [ ] **Require status checks to pass before merging**
  - [ ] Require branches to be up to date before merging
  - [ ] Add required status checks: `Repository Hygiene` (and `Next.js Checks` once `package.json` exists)
- [ ] **Block direct pushes to `main`** (including administrators if desired, or restrict who can push)
- [ ] **Do not allow bypassing the above settings** (recommended)
- [ ] **Restrict force pushes** (disable force-push on `main`)
- [ ] **Restrict branch deletion** (prevent deleting `main`)

### Additional Repository Settings
- [ ] **CODEOWNERS**: Replace placeholder comments in `.github/CODEOWNERS` with actual GitHub usernames/teams.
- [ ] **Vercel & Secrets**: Configure `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, and `NEXT_PUBLIC_SITE_URL` in Vercel (never in GitHub).
