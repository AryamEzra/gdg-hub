# Software Requirements Specification: GDG Hub
Version 1.1 | 24 December 2026 | Release: **5 January 2027** | Hosting: Vercel

## 1. Overview
One web app for our Google Developer Groups chapter (`[CHAPTER NAME]`) with two sections:
1. **History**: a public record of past members and projects. No login.
2. **LMS**: materials, assignments, submissions, grades, announcements and attendance for current students, run by mentors and leads.

**Out of scope for v1:** quizzes, chat, forums, certificates, payments, email notifications other than invites and password reset, languages other than English.

## 2. Team and ownership
| Code | Role | Owns |
|---|---|---|
| PM | Project manager | scope, follow-up, content, accounts, release |
| UX | UI/UX engineer | Figma, design tokens, design QA |
| FE1 | Frontend | app shell, public pages, history, admin UI |
| FE2 | Frontend | login, LMS screens |
| BE1 | Backend | database, auth, roles, security, invites |
| BE2 | Backend | LMS data logic, storage, attendance, CI |

## 3. Tech stack and architecture
- **`apps/web`:** Next.js (App Router, built on React), TypeScript, Tailwind CSS.
- **`apps/api`:** NestJS REST API, TypeScript.
- **Supabase:** Postgres, Auth, Storage. **Vercel:** two projects from one repo, one per app.

The web app uses Supabase **only for login**. All data goes through the API, sending the user's access token as `Authorization: Bearer`. The API verifies the token with Supabase, loads the profile, checks the role, then reads or writes using the secret key.

## 4. Roles
| Action | Visitor | Student | Mentor | Lead/Admin |
|---|---|---|---|---|
| View history | yes | yes | yes | yes |
| Apply to join | yes | - | - | - |
| View courses and materials | - | enrolled | assigned | all |
| Submit assignments | - | yes | - | - |
| Manage materials, assignments, grades, attendance | - | - | assigned courses | all |
| Approve applications, assign roles, manage courses and history | - | - | - | yes |

"Lead" and "Admin" are one role in the database: `admin`.

## 5. Functional requirements
Priority: **M** = must ship, **S** = ship if time allows.

### 5.1 Joining and login
| ID | P | Requirement |
|---|---|---|
| AUTH-1 | M | `/apply` collects full name, email, department, year of study, preferred track and a consent checkbox. One application per email. Includes a hidden honeypot field against spam. |
| AUTH-2 | M | Admin lists pending applications and approves or rejects each. |
| AUTH-3 | M | Approval sends an invite email with a link to the LMS. The user sets a password or signs in with Google using the same email. |
| AUTH-4 | M | Login, logout and password reset. |
| AUTH-5 | M | A signed-in user without an active profile sees only "Waiting for approval". |
| AUTH-6 | M | Admin changes roles and deactivates users. The first admin is set by SQL. |

### 5.2 History (public)
| ID | P | Requirement |
|---|---|---|
| HIS-1 | M | Timeline of academic years, newest first. |
| HIS-2 | M | Members by year: name, role, photo (initials if none), optional GitHub/LinkedIn. |
| HIS-3 | M | Projects: title, year, summary, description, image, tech tags, team, repo and demo links. |
| HIS-4 | M | Admin can add, edit and delete years, members and projects. |
| HIS-5 | S | Search and filter by year or tag. |

Members appear only with their consent and are removed on request. Emails and phone numbers are never shown publicly.

### 5.3 LMS
| ID | P | Requirement |
|---|---|---|
| LMS-1 | M | Admin creates courses (tracks), assigns mentors and enrolls students. |
| LMS-2 | M | Mentor adds materials: a file or a link, grouped by week. |
| LMS-3 | M | Mentor creates assignments: title, instructions, due date, max points. |
| LMS-4 | M | Student submits a file, a GitHub/URL link or both; may replace it until graded. Late submissions are accepted and flagged. |
| LMS-5 | M | Mentor lists submissions, downloads files, gives a score and feedback. |
| LMS-6 | M | Student sees own status, score and feedback. |
| LMS-7 | M | Mentor posts course announcements; admin can post to everyone. |
| LMS-8 | M | Student dashboard: courses, upcoming deadlines, latest announcements. |
| ATT-1 | M | Mentor creates a session (date, title) and marks each student present, late, absent or excused. |
| ATT-2 | M | Student sees own attendance and percentage: (present + late) / (sessions - excused). Show a dash if the divisor is 0. |

## 6. Pages
| Route | Access |
|---|---|
| `/`, `/history`, `/history/[year]`, `/history/projects/[id]`, `/apply` | public |
| `/login`, `/auth/confirm`, `/auth/set-password` | public |
| `/dashboard`, `/courses`, `/courses/[id]` (materials, assignments, announcements, attendance), `/courses/[id]/assignments/[aid]` | signed in |
| `/mentor/courses/[id]` | mentor, admin |
| `/admin/applications`, `/admin/users`, `/admin/courses`, `/admin/history` | admin |

## 7. Data model
All tables have `id uuid` primary key (except `profiles`, keyed to `auth.users.id`) and `created_at timestamptz`.

| Table | Columns |
|---|---|
| profiles | id, full_name, email, role (student, mentor, admin), status (pending, active, disabled) |
| applications | full_name, email (unique, lowercase), department, study_year, track, consent, status (pending, approved, rejected) |
| courses | title, description, is_active |
| course_members | course_id, user_id, role (student, mentor); unique(course_id, user_id) |
| materials | course_id, week, title, file_path, url |
| assignments | course_id, title, instructions, due_at, max_points |
| submissions | assignment_id, student_id, file_path, url, submitted_at; unique(assignment_id, student_id) |
| grades | submission_id (unique), score, feedback, graded_by |
| announcements | course_id (null = everyone), title, body, author_id |
| sessions | course_id, title, held_on |
| attendance | session_id, student_id, status; unique(session_id, student_id) |
| history_years | label (e.g. 2025/26), summary |
| history_members | year_id, full_name, role_title, photo_path, github_url, linkedin_url |
| history_projects | year_id, title, summary, description, image_path, tags text[], team text, repo_url, demo_url |

Schema changes live only in `supabase/migrations/`.

## 8. Security
- Enable RLS on every table with **no public policies**, so the browser key cannot touch data directly. The API (secret key) bypasses RLS, so **the API enforces section 4**.
- Every endpoint is protected by default (global auth guard); public ones are marked explicitly. Role guards plus ownership checks: enrolled, assigned, or own record.
- Validate all input with DTOs (`class-validator`) and a global `ValidationPipe` with `whitelist` and `forbidNonWhitelisted`.
- Users cannot change their own `role` or `status`. Students cannot change a submission once graded.
- CORS allows only the web app's URLs. Rate limit `POST /applications` and check its honeypot.
- Storage: `history` bucket public read; `materials` and `submissions` private. The API issues signed upload and download URLs after checking permission; files go from the browser straight to Storage. Submission path: `course_id/assignment_id/student_id/filename`.
- Upload limit 10 MB; allow pdf, docx, pptx, zip, png, jpg. Only http/https links.
- The secret key exists only in the API environment.

## 8a. API endpoints (prefix `/api`)
| Module | Endpoints | Access |
|---|---|---|
| history | `GET /history/years`, `GET /history/years/:id`, `GET /history/projects/:id` | public |
| history admin | `POST, PATCH, DELETE` on `/history/years`, `/members`, `/projects` | admin |
| applications | `POST /applications` | public |
| applications | `GET /applications`, `POST /applications/:id/approve`, `/reject` | admin |
| users | `GET /me` | signed in (including pending) |
| users | `GET /users`, `PATCH /users/:id` | admin |
| courses | `GET /courses`, `GET /courses/:id` | members, admin |
| courses | `POST, PATCH /courses`, `POST, DELETE /courses/:id/members` | admin |
| materials, assignments, announcements | `GET, POST` under `/courses/:id/...`; `PATCH, DELETE` by id | read: members; write: mentor, admin |
| announcements (all) | `POST /announcements` | admin |
| submissions | `POST /assignments/:id/submission`, `GET .../submission/me` | enrolled student |
| grading | `GET /assignments/:id/submissions`, `PUT /submissions/:id/grade` | mentor, admin |
| attendance | `POST, GET /courses/:id/sessions`, `PUT /sessions/:id/attendance` | mentor, admin |
| attendance | `GET /courses/:id/attendance/me` | student |
| files | `POST /files/upload-url`, `POST /files/download-url` | by permission |

Swagger docs at `/api/docs` in development are the contract between frontend and backend.

## 9. Email
Supabase's built-in email is for testing only and will not deliver to students. Configure **custom SMTP** in Supabase. Simplest without a domain: a chapter Gmail account with an app password (needs 2-step verification). Then raise the Auth email rate limit and send invites in small batches. Invite and reset links go through `/auth/confirm`; set the Site URL and redirect URLs in Supabase.

## 10. Design
- Colors: Blue `#4285F4`, Red `#EA4335`, Yellow `#F9AB00`, Green `#34A853`, text `#1E1E1E`, background `#FFFFFF`, surface `#F1F3F4`.
- Font: Google Sans from Google Fonts (`next/font/google`), fallback Roboto, sans-serif.
- Use official GDG logo files and follow GDG brand guidelines. Do not redraw, recolor or stretch logos.
- Blue for primary actions. Do not use yellow or light colors for small text. Never show status by color alone.

## 11. Quality requirements
- Works from 360 px phones to desktop.
- Every list has loading, empty and error states.
- Keyboard usable, visible focus, labels on inputs, alt text on images.
- Pages usable within about 3 seconds on mobile data; images via `next/image`; paginate lists over 50.
- Times stored in UTC, shown in `Africa/Addis_Ababa`.

## 12. Deployment
Public GitHub repo in the chapter organization (free Vercel cannot deploy private organization repos). Never commit secrets or real student data. `main` deploys to production. One Supabase project for development and a second for production.

Vercel projects: root directory `apps/web` and `apps/api`.

| App | Environment variables |
|---|---|
| web | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `NEXT_PUBLIC_API_URL` |
| api | `SUPABASE_URL`, `SUPABASE_SECRET_KEY`, `WEB_URL` |

## 13. Milestones (25 Dec to Tue 5 Jan)
| Date | Milestone |
|---|---|
| 26 Dec | Repo, deploys, database and wireframes ready |
| 27 Dec | API request and response shapes agreed |
| 29 Dec | Apply, invite, login and roles work |
| 2 Jan | All must-have features merged (feature freeze) |
| 3 Jan | Testing and security check done |
| 5 Jan | Production release |

If behind on 30 December, drop all **S** items.

## 14. Acceptance test
1. A visitor browses history on a phone without logging in.
2. A student applies, is approved, receives the email and logs in.
3. A mentor adds a material and an assignment; the student sees both and submits.
4. The mentor grades it; the student sees the score and feedback.
5. The mentor records attendance; the student sees the percentage.
6. A student cannot see another student's submission or open admin pages.
