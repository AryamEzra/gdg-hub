# Software Requirements Specification: GDG Hub
Version 1.1 | 26 December 2026 | Release: **8 January 2027** | Hosting: Vercel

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
One **Next.js** app (App Router, React, TypeScript, Tailwind) for frontend and backend, with **Supabase** (Postgres, Auth, Storage, Row Level Security), Zod for validation and one Vercel project.

Server Components read data. Changes go through **Route Handlers** under `/api`. Both use a Supabase client carrying the user's session, so RLS applies. There is no separate backend service; NestJS can be reconsidered later if there is a clear need.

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
- RLS is **enabled on every table** with explicit policies that follow section 4.
- Route Handlers also check the signed-in user, role and ownership (enrolled, assigned or own record) and validate input with Zod. Hidden buttons are not security.
- **RLS and permission checks are tested** for visitor, pending user, student, mentor and admin, including what each must be refused.
- Visitors may read history tables and submit an application (status forced to pending). Nothing else.
- Users cannot change their own `role` or `status`. Grades are a separate table students cannot write. Submissions cannot change once graded.
- Storage: `history` bucket public read, admin write. `materials` and `submissions` are private with Storage policies and signed URLs. Submission path: `course_id/assignment_id/student_id/filename`.
- Upload limit 10 MB; allow pdf, docx, pptx, zip, png, jpg. Files go from the browser straight to Storage. Only http/https links.
- The secret key is used only in server code, for invites. Never prefix it `NEXT_PUBLIC_`.
- Rate limit or honeypot protection on the application form.

## 8a. API (Route Handlers under `/api`)
| Area | Routes | Access |
|---|---|---|
| applications | `POST /applications`; approve and reject `POST /applications/:id/...` | public; admin |
| users | `PATCH /users/:id` | admin |
| courses and enrollment | `/courses`, `/courses/:id/members` | admin |
| materials, assignments, announcements | under `/courses/:id/...` | mentor, admin |
| submissions | `POST /assignments/:id/submission` | enrolled student |
| grading | `PUT /submissions/:id/grade` | mentor, admin |
| attendance | `/courses/:id/sessions`, `PUT /sessions/:id/attendance` | mentor, admin |
| history | `/history/...` changes | admin |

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

Environment variables: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `NEXT_PUBLIC_SITE_URL`.

## 13. Milestones (26 Dec to Fri 8 Jan)
| Date | Milestone |
|---|---|
| 27 Dec | Repo, deploy, database and wireframes ready |
| 28 Dec | API request and response shapes agreed |
| 31 Dec | Apply, invite, login and roles work |
| 4 Jan | All must-have features merged (feature freeze) |
| 6 Jan | Testing and security check done |
| 7 Jan | Holiday (Genna), no planned work |
| 8 Jan | Production release |

If behind on 1 January, drop all **S** items.

## 14. Acceptance test
1. A visitor browses history on a phone without logging in.
2. A student applies, is approved, receives the email and logs in.
3. A mentor adds a material and an assignment; the student sees both and submits.
4. The mentor grades it; the student sees the score and feedback.
5. The mentor records attendance; the student sees the percentage.
6. A student cannot see another student's submission or open admin pages.
