# Development Environment Recovery Guide (`jeetphysics.in`)

This document captures the verified Windows development environment, repository configuration, external service requirements, and recovery steps for **jeetphysics.in** following a fresh Windows OS installation.

> **Security Note:** Never commit `.env.local` or secret values to version control (`.env*` is excluded by `.gitignore`). Only environment variable **names** are documented here.

---

## 1. Software Status & Verified Versions

Distinction between **software actually installed on this Windows machine** and **versions recorded in project metadata/caches**:

### Installed on Current Windows Workstation

| Component | Verified Command Output | Status & Notes |
| --- | --- | --- |
| **Git for Windows** | `git version 2.56.1.windows.2` | Installed globally (`git --version`). Required for GitHub HTTPS sync. |
| **Node.js** | `v26.15.0` | Installed globally (`node -v`). Satisfies `@supabase/supabase-js@2.115.0` engine requirement (`>=22.0.0`) and runs ESM `.js` scripts (`dev.js`, `api/resources/sign-url.js`) natively without `"type": "module"` in `package.json`. |
| **npm** | `12.2.3` | Installed globally (`npm -v`, upgraded during recovery). Lockfile uses `lockfileVersion: 3`. |
| **Chromium Browser** *(Edge / Chrome)* | Modern desktop build | Needed for local testing and headless CDP verification scripts in `scratch/`. |

### Not Globally Installed / Project Metadata & Cache Only

| Component | Observed State | Notes |
| --- | --- | --- |
| **Vercel CLI** | **Not installed globally** (`vercel --version` fails) | `npm run dev` invokes `npx vercel dev` via `dev.js`, resolved through npm's `_npx` cache (`"vercel": "^69.1.0"` recorded in `%LOCALAPPDATA%\npm-cache\_npx`). Can be installed globally with `npm install -g vercel` if desired. |
| **Supabase CLI** | **Not installed** (`supabase --version` fails) | Project file `supabase/.temp/cli-latest` records `v2.116.0` as historical repository metadata only—it does not mean the CLI binary is installed on this OS. Only needed if pulling/pushing database migrations locally. |

### Project NPM Dependencies (`package.json` / `package-lock.json`)

No bundler or build step is used (`vercel.json` sets `"outputDirectory": "."`).

| Package | `package.json` | `package-lock.json` | Purpose |
| --- | --- | --- | --- |
| `@supabase/supabase-js` | `^2.45.0` | `2.115.0` | Server-side `/api/resources/sign-url` client and Node scripts. |
| `pdf-lib` | `^1.17.1` | `1.17.1` | PDF stream optimization & verification utilities. |
| `dotenv` *(devDependency)* | `^16.4.5` | `16.6.1` | Env utilities (note: `dev.js` parses `.env.local` directly). |

### Frontend Runtime Libraries (No Build Required)

- **Self-hosted**: Mozilla PDF.js `v3.11.174` under `vendor/pdfjs/` (`pdf.min.js`, `pdf.worker.min.js`), used by `lib/protectedViewer.js`.
- **Browser CDNs** (require internet access):
  - `@supabase/supabase-js` ES module via `<script type="importmap">` (`https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm`)
  - `pdf-lib@1.17.1` UMD (`https://unpkg.com/pdf-lib@1.17.1/dist/pdf-lib.min.js`) in `admin/academic/resources.html`
  - `katex@0.16.9` CSS, JS, and `auto-render` (`cdn.jsdelivr.net`) in `numericals/` and `subjects/`
  - `@phosphor-icons/web@2.1.1` (`unpkg.com`)
  - Google Fonts (`Outfit`, `Inter`, `JetBrains Mono`, `Playfair Display`)

---

## 2. Fresh Windows Recovery Commands

After installing **Git for Windows** and **Node.js (>=22 LTS)**, perform these one-time Windows configuration fixes before running project commands in PowerShell:

### A. Allow PowerShell to Run `npm` / `npx` Shims

On a clean Windows install, PowerShell blocks `C:\Program Files\nodejs\npm.ps1` with `PSSecurityException`. Enable `RemoteSigned` for the current user:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Verify runtimes:

```powershell
git --version
node -v
npm -v
```

### B. Resolve Git Ownership Warning (`dubious ownership`)

If the repository lives on an existing drive/partition (e.g., `G:\Jeetphysics.in`) created under a previous Windows SID, Git will reject commands until the folder is marked safe (or NTFS ownership is updated):

```powershell
git config --global --add safe.directory G:/Jeetphysics.in
```

### C. Restore NPM Dependencies (If `node_modules/` Is Absent)

If cloning fresh or if `node_modules/` is missing:

```powershell
npm ci
```

---

## 3. GitHub Repository Configuration

- **Repository URL (`origin`)**: `https://github.com/biswajitm559-del/jeetphysics.git`
- **Default / Production Branch**: `main`
- **Local Git Author Settings** (already recorded in `.git/config`):
  - `user.name`: `Biswajit Sahu`
  - `user.email`: `biswajitm559@gmail.com`
- **State Verified During Recovery**:
  - `main` synced with `origin/main` at commit `b73bc79` (`fix: bust stale admin CMS client cache`), clean working tree.

Common verification commands:

```powershell
git remote -v
git fetch origin
git status -sb
git log -1 --oneline
```

*(Sign in via Git Credential Manager over HTTPS when pushing to `origin`.)*

---

## 4. Vercel Configuration

- **Project Linkage (`.vercel/project.json`)**:
  - `projectName`: `jeetphysics`
  - `projectId`: `prj_K8wm3vTrHujxAKIIMf6CJgE8SiHI`
  - `orgId`: `team_NU8eRgWN9wrEglScXlIInLhb`
- **Platform Configuration (`vercel.json`)**:
  - `"version": 2`
  - `"outputDirectory": "."` (serves repository root directly; no build command)
  - `"cleanUrls": true`, `"trailingSlash": false`
  - **Rewrites**: Maps semantic routes (`/subjects/...`, `/syllabus/...`, `/papers/...`, `/semesters/...`, `/previous-year-questions/...`, `/unit-wise-notes/...`, `/unit-wise-qna/...`, `/lab-manuals/...`, `/viva-questions/...`, `/experiment-notes/...`, `/study-material/...`, `/other-resources/...`, `/formulae-bank/...`, `/solved-numericals/...`, `/resources/...`, `/entrance-exams/...`, `/admin/academic`, `/admin/academic/resources`) to their corresponding root `.html` templates.
  - **Headers**: Security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `X-XSS-Protection: 1; mode=block`, `Referrer-Policy: strict-origin-when-cross-origin`) and `Cache-Control: public, max-age=31536000, immutable` on `.(css|js|woff2|png|jpg|svg|ico)` assets.
- **Serverless Function (`api/resources/sign-url.js`)**:
  - `GET /api/resources/sign-url?file_id=<uuid>&redirect=<true|false>`
  - Validates UUID `file_id`, checks `academic-resources` bucket, enforces `is_active && publication_status === 'PUBLISHED'` (or verifies a Bearer JWT against `auth.getUser()` + `public.admin_users`), and returns a 300-second Supabase Storage signed URL.
- **Vercel CLI Commands**:
  - `npx vercel login` — authenticate CLI session if `.vercel` / user credentials were wiped
  - `npx vercel --prod` — deploy directly from CLI (alternatively, pushing to `main` triggers Git-integrated deployment on Vercel)

---

## 5. Supabase Requirements & Environment Variables

### Backend Services Used

- **Supabase Project URL**: `https://fjqrgbrfvydokwqbbstb.supabase.co`
- **Database (PostgreSQL + RLS)**:
  - Tracked migrations in `supabase/migrations/`:
    - `20260831_initial_schema.sql` (legacy initial 15-paper schema)
    - `20260904_phase2_clean_architecture.sql` (`admin_users`, `resource_types`, `subjects`, `semesters`, `papers`, `resources`, `resource_files`, `student_queries`, integrity triggers, `is_admin()`, RLS policies, and `academic-resources` private bucket)
    - `20260904_phase3_seed_physics_curriculum.sql` (seeds `physics` active, `mathematics`/`chemistry` inactive, Semesters I–VI, and 30 Physics papers)
  - **Important Schema Note**: Live frontend/admin modules (`lib/supabaseClient.js`, `admin/academic/index.html`, `admin/academic/resources.html`, `entrance-exams.html`, `entrance-exam.html`) also require **`academic_streams`**, **`entrance_exams`**, **`entrance_topics`**, `subjects.stream_id`, and `resources.entrance_exam_id` / `resources.entrance_topic_id`. These tables/columns are already live in the hosted Supabase project but do **not** have migration files in `supabase/migrations/`.
- **Authentication**: Supabase Auth (`signInWithPassword`) paired with `public.admin_users` (`is_active = true`), enforced by `admin/auth-guard.js`, PostgreSQL RLS, and `/api/resources/sign-url`.
- **Storage**: Private bucket `academic-resources` (PDFs only, 50 MB max; client uploads use standard upload `<= 6 MB` and TUS resumable upload `> 6 MB`).

### Required Application Environment Variables (`.env.local` & Vercel Project Settings)

Copy `.env.example` to `.env.local` if setting up a fresh clone, and populate these keys:

- `SUPABASE_SERVICE_ROLE_KEY` — **Server-only** Supabase service role key (**strictly required** by `api/resources/sign-url.js`; returns HTTP 500 if missing; never expose in browser code)
- `NEXT_PUBLIC_SUPABASE_URL` — Public Supabase project URL (read by `api/resources/sign-url.js` and Node usage of `lib/supabaseClient.js`, which both fall back to `https://fjqrgbrfvydokwqbbstb.supabase.co` when unset)
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` — Public Supabase anonymous key (read by Node usage of `lib/supabaseClient.js`, with fallback in client code for static browser delivery)
- `NEXT_PUBLIC_SITE_URL` — Canonical site URL (`https://jeetphysics.in`, documented in `.env.example` and `.env.local`; current HTML/JS files hardcode `https://jeetphysics.in`)

### Vercel CLI–Managed, Optional & Legacy Variables

- `VERCEL_OIDC_TOKEN` — Written locally into `.env.local` by Vercel CLI (`# Created by Vercel CLI`); **not** read by any application code (`dev.js`, `api/resources/sign-url.js`, or frontend modules) and **not** a manually configured Vercel Project Settings secret.
- `SUPABASE_URL` — Optional server-only override checked before `NEXT_PUBLIC_SUPABASE_URL` in `api/resources/sign-url.js`.
- `GEMINI_API_KEY`, `USE_DEMO_MODE` — Listed in `.env.example` and legacy `CHATBOT_*.md` docs; not referenced anywhere in current active code.

### Git Tracking & `.gitignore` Verification

Verified with `git check-ignore -v .env.local` and `git ls-files .env.example .env.local`:
- `.env.local` (along with `.env`, `.env.*.local`, and any `.env*` file) is **excluded** by `.gitignore` (explicitly listed at lines 8–12 and matched by rule `.env*` at line 27).
- `.env.example` **is tracked** in Git and serves as the safe template.
- `.vercel/` is also excluded by `.gitignore` (lines 15 and 26).

---

## 6. Local Development Procedure

Verified `scripts` in `package.json`:
- `"dev": "node dev.js"`
- `"start": "npx serve ."`

### Full Local Development Server (Recommended)

`npm run dev` executes `node dev.js`, which parses `.env.local` into a copy of `process.env` and spawns `npx vercel dev` (supporting `vercel.json` clean URLs, rewrites, and `/api/resources/sign-url`):

```powershell
npm run dev
```

- Default URL: `http://localhost:3000` *(if port `3000` is already in use, Vercel CLI automatically binds to `http://localhost:3001` and prints the active URL)*.
- Note: Node emits a non-fatal `[MODULE_TYPELESS_PACKAGE_JSON]` warning when executing `dev.js` because `package.json` omits `"type": "module"`.
- Key routes to verify locally:
  - `/` (`index.html`)
  - `/syllabus/science` & `/subjects/science/physics`
  - `/papers/science/physics/semester-i/paper-1-mathematical-physics-1`
  - `/entrance-exams`
  - `/numericals/`
  - `/admin/login` & `/admin/academic`

### Static-Only Fallback Server

`npm start` executes `npx serve .` (resolved via `npx`, not listed in `package.json` dependencies) for quick HTML/CSS checks that do **not** require `vercel.json` rewrites or `/api/resources/sign-url` PDF signing:

```powershell
npm start
```

*(Rewritten routes like `/papers/...` and the protected PDF viewer will not resolve under `serve`.)*
