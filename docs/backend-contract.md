# GDG Hub Backend Technical Contract

> Status: Draft
> Version: 0.1

## 1. Architecture Overview

## 2. Database Schema

### 2.1 General Conventions

- PostgreSQL is the primary relational database, managed through Supabase.
- Primary keys use UUIDs.
- All tables include `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` and `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`, except `profiles`.
- `profiles.id` references `auth.users.id` and acts as its primary key.
- Timestamps are stored in UTC.
- Email addresses are normalized to lowercase before persistence.
- Foreign keys and database constraints enforce data integrity independently of application validation.

### 2.2 Tables

#### profiles

Represents an application user and their global access level.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK, FK → auth.users.id |
| full_name | TEXT | NOT NULL |
| email | TEXT | NOT NULL, UNIQUE |
| role | TEXT | NOT NULL |
| status | TEXT | NOT NULL |

Global roles: `student`, `mentor`, `admin`.

Account statuses: `pending`, `active`, `disabled`.

#### applications

Stores applications submitted by prospective members.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| full_name | TEXT | NOT NULL |
| email | TEXT | NOT NULL, UNIQUE, lowercase |
| department | TEXT | NOT NULL |
| study_year | TEXT | NOT NULL |
| track | TEXT | NOT NULL |
| consent | BOOLEAN | NOT NULL |
| status | TEXT | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

#### courses

Represents an LMS course or learning track.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| title | TEXT | NOT NULL |
| description | TEXT | |
| is_active | BOOLEAN | NOT NULL DEFAULT true |
| created_at | TIMESTAMPTZ | NOT NULL |

#### course_members

Associates users with courses and defines their course-level role.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| course_id | UUID | FK → courses.id |
| user_id | UUID | FK → profiles.id |
| role | TEXT | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

Unique constraint: `(course_id, user_id)`.

Course-level roles: `student`, `mentor`.

#### materials

Stores course learning resources.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| course_id | UUID | FK → courses.id |
| week | INTEGER | NOT NULL |
| title | TEXT | NOT NULL |
| file_path | TEXT | |
| url | TEXT | |
| created_at | TIMESTAMPTZ | NOT NULL |

A material must contain exactly one of `file_path` or `url`.

#### assignments

Stores course assignments.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| course_id | UUID | FK → courses.id |
| title | TEXT | NOT NULL |
| instructions | TEXT | NOT NULL |
| due_at | TIMESTAMPTZ | |
| max_points | NUMERIC | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

#### submissions

Stores a student's submission for an assignment.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| assignment_id | UUID | FK → assignments.id |
| student_id | UUID | FK → profiles.id |
| file_path | TEXT | |
| url | TEXT | |
| submitted_at | TIMESTAMPTZ | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

Unique constraint: `(assignment_id, student_id)`.

A submission must contain at least one of `file_path` or `url`. A student may replace their submission until it has been graded.

#### grades

Stores grading information for a submission.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| submission_id | UUID | FK → submissions.id, UNIQUE |
| score | NUMERIC | NOT NULL |
| feedback | TEXT | |
| graded_by | UUID | FK → profiles.id |
| created_at | TIMESTAMPTZ | NOT NULL |

Score must be non-negative and must not exceed the assignment's `max_points`. The cross-table limit requires enforcement beyond a simple column CHECK constraint.

#### announcements

Stores course-specific and global announcements.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| course_id | UUID | FK → courses.id, NULL for global |
| title | TEXT | NOT NULL |
| body | TEXT | NOT NULL |
| author_id | UUID | FK → profiles.id |
| created_at | TIMESTAMPTZ | NOT NULL |

#### sessions

Represents a course attendance session.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| course_id | UUID | FK → courses.id |
| title | TEXT | NOT NULL |
| held_on | DATE | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

#### attendance

Records attendance for individual students in sessions.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| session_id | UUID | FK → sessions.id |
| student_id | UUID | FK → profiles.id |
| status | TEXT | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

Unique constraint: `(session_id, student_id)`.

Valid statuses: `present`, `late`, `absent`, `excused`.

#### history_years

Represents a chapter year or historical period.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| label | TEXT | NOT NULL |
| summary | TEXT | |
| created_at | TIMESTAMPTZ | NOT NULL |

#### history_members

Stores historical chapter member profiles.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| year_id | UUID | FK → history_years.id |
| full_name | TEXT | NOT NULL |
| role_title | TEXT | NOT NULL |
| photo_path | TEXT | |
| github_url | TEXT | |
| linkedin_url | TEXT | |
| created_at | TIMESTAMPTZ | NOT NULL |

#### history_projects

Stores historical projects.

| Column | Type | Constraints |
 | --- | --- | --- |
| id | UUID | PK |
| year_id | UUID | FK → history_years.id |
| title | TEXT | NOT NULL |
| summary | TEXT | NOT NULL |
| description | TEXT | |
| image_path | TEXT | |
| tags | TEXT[] | |
| team | TEXT | |
| repo_url | TEXT | |
| demo_url | TEXT | |
| created_at | TIMESTAMPTZ | NOT NULL |

## 3. Entity Relationships

- `auth.users` → `profiles`: one-to-one.
- `courses` → `course_members`: one-to-many.
- `profiles` → `course_members`: one-to-many.
- `courses` → `materials`: one-to-many.
- `courses` → `assignments`: one-to-many.
- `assignments` → `submissions`: one-to-many.
- `profiles` → `submissions`: one-to-many.
- `submissions` → `grades`: zero-or-one.
- `profiles` → `grades`: one-to-many through `graded_by`.
- `courses` → `announcements`: one-to-many; nullable `course_id` represents global announcements.
- `profiles` → `announcements`: one-to-many through `author_id`.
- `courses` → `sessions`: one-to-many.
- `sessions` → `attendance`: one-to-many.
- `profiles` → `attendance`: one-to-many.
- `history_years` → `history_members`: one-to-many.
- `history_years` → `history_projects`: one-to-many.

Applications are independent records until the approval and account-provisioning workflow associates an approved applicant with an authenticated account.

## 4. Authentication and Authorization

## 5. API Conventions

## 6. API Contracts

### 6.1 Applications and Users

### 6.2 Courses and Memberships

### 6.3 Materials

### 6.4 Assignments and Submissions

### 6.5 Grading

### 6.6 Announcements

### 6.7 Attendance

### 6.8 History

## 7. Validation and Error Handling

## 8. Security and RLS

## 9. Open Questions
