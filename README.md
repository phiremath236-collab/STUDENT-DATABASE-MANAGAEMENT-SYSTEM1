# StudentHub — Smart Student Database Management System

A modern, full-stack Student Database Management System (SDMS) built with **Next.js (App Router)**, **TypeScript**, **Tailwind CSS**, **Radix/shadcn UI**, **Recharts**, **React Hook Form + Zod**, and **Supabase PostgreSQL + Auth**.

## Features

- **Premium SaaS Dashboard**: KPI cards, enrollment growth area chart, department distribution bar chart, gender distribution donut chart, and recent admissions table.
- **Role-Based Authentication**: Admin & Staff login, logout, forgot password, protected routes via Next.js middleware, and granular staff permission toggles.
- **Student Management**: Full CRUD with auto-generated Student IDs (`STU-YYYY-NNNN`), profile photo upload/URL, search, multi-filter (department, course, status), sorting, pagination, and safe CSV export.
- **Dedicated Student Profiles**: Personal, academic, contact, and guardian details, attendance percentage summary, enrolled courses, and recent attendance history.
- **Department & Course Management**: Create, edit, and delete departments and courses with live enrolled student counts and relational integrity checks.
- **Attendance Management**: Bulk daily attendance marking (Present / Absent / Late / Excused) with department & course filters, history logs, CSV export, and stacked analytics charts.
- **Reports & Analytics**: Department-wise student reports, course enrollment reports, monthly admission trends, gender breakdown, attendance rates, date/department filters, CSV export, and print-ready layout.
- **Global Search & UX Polish**: `Ctrl+K` global command search, notifications derived from live records, light/dark mode toggle, responsive sidebar drawer, confirmation dialogs, toast notifications, loading skeletons, and empty states.

## Tech Stack

- **Frontend**: Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4
- **UI**: Radix UI primitives (shadcn/ui architecture), Lucide React, Sonner, next-themes
- **Forms & Validation**: React Hook Form, Zod
- **Charts**: Recharts
- **Database & Auth**: Supabase PostgreSQL (`@supabase/supabase-js`, `@supabase/ssr`) with Row Level Security (RLS)
- **Deployment**: Vercel

## Getting Started Locally

### 1. Install dependencies

```bash
npm install
```

### 2. Run in Local Preview Mode (Optional, before Supabase setup)

If `.env.local` is not configured yet, StudentHub runs in **Local Preview Mode** with data persisted locally in `.studenthub-data/store.json` so you can test every route, form, role, chart, and CSV export immediately.

Demo credentials (Local Preview Mode only):
- **Admin**: `admin@studenthub.edu` / `Admin@123`
- **Staff**: `staff@studenthub.edu` / `Staff@123`

### 3. Connect Live Supabase PostgreSQL & Auth (Production)

1. Create a new project in [Supabase](https://supabase.com/).
2. In **SQL Editor**, run the migration files in order:
   - `supabase/migrations/001_initial_schema.sql`
   - `supabase/migrations/002_seed_data.sql` (optional sample data)
3. In **Authentication → Providers**, keep Email enabled. Create Admin/Staff users in **Authentication → Users**, and set a user's `role` to `admin` in `public.profiles` (SQL Editor):
   ```sql
   update public.profiles set role = 'admin' where email = 'your-admin@college.edu';
   ```
4. Copy `.env.example` to `.env.local` and fill in your credentials:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
   NEXT_PUBLIC_SITE_URL=http://localhost:3000
   ```
   > **Security**: Never place `SUPABASE_SERVICE_ROLE_KEY` in client code or `NEXT_PUBLIC_*` variables.
5. Start the development server:
   ```bash
   npm run dev
   ```

## Database Schema

Defined in `supabase/migrations/001_initial_schema.sql`:
- `profiles` — User accounts linked to `auth.users` with `role` (`admin` | `staff`) and JSONB `permissions`
- `departments` — Academic departments with unique codes
- `courses` — Courses/degree programs assigned to departments
- `students` — Student records with auto-generated `student_id` (`STU-YYYY-NNNN`) trigger
- `enrollments` — Student-to-course academic enrollments (auto-synced on student creation)
- `attendance` — Daily attendance records unique per `(student_id, course_id, attendance_date)`

All tables enforce **Row Level Security (RLS)**, foreign keys, check constraints, indexes, and `updated_at` triggers.

## Deploying to Vercel

1. Push this repository to GitHub (initialize git if not already initialized):
   ```bash
   git init
   git add .
   git commit -m "Initial commit: StudentHub SDMS"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
2. Go to [Vercel](https://vercel.com/) → **Add New → Project** and import your GitHub repository.
3. Configure **Environment Variables** in Vercel Project Settings:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `NEXT_PUBLIC_SITE_URL` (your Vercel production URL, e.g., `https://studenthub.vercel.app`)
4. In Supabase **Authentication → URL Configuration**, add your Vercel URL (`https://studenthub.vercel.app`) to **Site URL** and `https://studenthub.vercel.app/auth/callback` to **Redirect URLs**.
5. Click **Deploy**.

## Verification Commands

```bash
npm run typecheck
npm run lint
npm run build
```

