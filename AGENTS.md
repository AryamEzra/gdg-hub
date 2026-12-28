# AI Coding Agent Instructions (`AGENTS.md`)

This file provides repository-wide instructions for AI coding agents working on **GDG Hub**.

## 1. Source of Truth & Scope
- Treat [SRS.md](file:///home/nahom/Projects/work/gdg/gdg-hub/SRS.md) as the source of truth for product requirements and agreed architecture.
- Respect approved architectural decisions in [docs/ARCHITECTURE_DECISIONS.md](file:///home/nahom/Projects/work/gdg/gdg-hub/docs/ARCHITECTURE_DECISIONS.md).
- Do **not** independently make major product or architectural decisions. If requirements are ambiguous, ask for clarification or propose options.

## 2. Inspect Before Acting
- Inspect existing code, configuration, and documentation before implementing changes.
- **Never** invent repository structure, file paths, APIs, npm scripts, or dependencies that do not exist.
- Do not silently modify unrelated files.
- Do not introduce new dependencies without clear justification.

## 3. Database, Security & Data Hygiene
- Do **not** create or modify database schema outside `supabase/migrations/`.
- Ensure Row Level Security (RLS) and Route Handler authorization/Zod validation rules from `SRS.md` are respected.
- **Never** expose secrets, tokens, or `SUPABASE_SECRET_KEY` (never prefix it with `NEXT_PUBLIC_`).
- **Never** use real student data in code, tests, seed data, or documentation examples.

## 4. Code Quality & Verification
- Follow existing repository conventions and TypeScript/Next.js best practices.
- Add appropriate tests for behavioral changes.
- Run relevant checks (linting, type checking, tests, build — as configured in `package.json`) before claiming completion.
- Never claim tests or checks passed if they were not actually run.

## 5. Reporting
When finishing a task, always report:
1. Modified or created files.
2. Key decisions made.
3. Exact commands run and their actual verification results.
4. Any unresolved issues, assumptions, or next steps.
5. Clearly distinguish implemented work from proposals.
