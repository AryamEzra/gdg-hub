# Architectural Decision Records (ADRs)

This document tracks significant architectural and technical decisions for **GDG Hub**.

## How to Document a Decision

When making a significant architectural change, add a new entry below using this structure:
- **ID & Title**: `ADR-XXX: Short descriptive title`
- **Date & Status**: `YYYY-MM-DD` | `Proposed` / `Accepted` / `Superseded` / `Rejected`
- **Source**: Reference to `SRS.md`, issue, or team discussion
- **Context / Problem**: What problem are we solving?
- **Considered Alternatives**: What other options were evaluated?
- **Decision**: What was chosen?
- **Reasons & Trade-offs**: Why was this chosen and what are the trade-offs?
- **Consequences**: What does this mean for the codebase and team?

---

## Index

| ID | Title | Status | Source |
|---|---|---|---|
| [ADR-001](#adr-001-nextjs-app-router-monolith-with-route-handlers) | Next.js App Router Monolith with Route Handlers | Accepted | `SRS.md` §3, §8a |
| [ADR-002](#adr-002-supabase-for-database-auth-storage-and-rls) | Supabase for Database, Auth, Storage, and RLS | Accepted | `SRS.md` §3, §7, §8 |
| [ADR-003](#adr-003-vercel-deployment-and-public-github-repository) | Vercel Deployment and Public GitHub Repository | Accepted | `SRS.md` §12 |

---

## Decisions

### ADR-001: Next.js App Router Monolith with Route Handlers
- **Date & Status**: 2026-12-26 | **Accepted**
- **Source**: `SRS.md` §3, §8a
- **Context / Problem**: The team needs a fast, unified architecture for both the public History site and the LMS, deliverable by a small team on a tight timeline.
- **Considered Alternatives**: Separate backend service (e.g., NestJS).
- **Decision**: Use one Next.js (App Router, React, TypeScript, Tailwind CSS) application. Server Components read data; mutations go through Next.js Route Handlers under `/api` with Zod validation.
- **Reasons & Trade-offs**: Reduces deployment and operational overhead compared to maintaining a separate backend service. NestJS can be reconsidered later if a clear need arises.
- **Consequences**: Frontend and backend share one repository, TypeScript types, and Vercel deployment pipeline.

### ADR-002: Supabase for Database, Auth, Storage, and RLS
- **Date & Status**: 2026-12-26 | **Accepted**
- **Source**: `SRS.md` §3, §7, §8
- **Context / Problem**: The application requires PostgreSQL, authentication (invites, password reset, Google sign-in), file storage, and strict role-based access control.
- **Considered Alternatives**: Custom auth/storage or separate database hosting.
- **Decision**: Use Supabase (PostgreSQL, Auth, Storage, Row Level Security). All schema and RLS changes must live exclusively in `supabase/migrations/`.
- **Reasons & Trade-offs**: Built-in RLS and Storage policies enforce security at the database layer alongside Route Handler checks. Requires disciplined migration management.
- **Consequences**: Separate Supabase projects are used for development and production; `SUPABASE_SECRET_KEY` must remain server-only.

### ADR-003: Vercel Deployment and Public GitHub Repository
- **Date & Status**: 2026-12-26 | **Accepted**
- **Source**: `SRS.md` §12
- **Context / Problem**: The chapter needs zero-cost, reliable hosting for the Next.js application.
- **Considered Alternatives**: Self-hosting or paid organization plans.
- **Decision**: Host on Vercel connected to a public GitHub repository in the chapter organization, with `main` deploying to production.
- **Reasons & Trade-offs**: Free Vercel tier cannot deploy private organization repositories. Making the repo public requires strict hygiene against committing secrets or real student data.
- **Consequences**: Automated hygiene checks and strict PR reviews are mandatory to prevent accidental secret or PII exposure.
