<div align="center">

# MOMENTUM OS

### *"Build Systems, Not Motivation."*

An offline-first **Personal Productivity Operating System** & **AI Co-Pilot** that pairs a tactile, marker-drawn **Cozy Desk** (featuring Sparky the Cat) with a high-density **Studio Mission Control** for tasks, habits, academics, career pipelines, and deep focus.

[![Watch Demo](https://img.shields.io/badge/Demo_Video-52s_Walkthrough-D85A2A?style=for-the-badge&logo=youtube&logoColor=white)](docs/assets/momentum-os-demo.mp4)
[![Deploy with Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FHaus-Nous%2Fmomentum_os)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React 19](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_v4-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Zustand](https://img.shields.io/badge/Zustand-5-443E38?style=for-the-badge)](https://zustand-demo.pmnd.rs/)
[![Dexie.js](https://img.shields.io/badge/Dexie.js-IndexedDB-FF6F00?style=for-the-badge)](https://dexie.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Groq AI](https://img.shields.io/badge/Groq-LLM_%26_Whisper-F55036?style=for-the-badge)](https://groq.com/)

</div>

---

## Product Walkthrough & Visual Preview

> **52-Second End-to-End Demo (with Voiceover)** (`1440×900`): Recorded inside the **Cozy Cat Marker Desk OS** — Sparky onboarding → Cozy Home Base desk interactions → Live AI Assistant parsing → Cozy Habits (Knitted Scarf & RPG Studio View) → Tasks (5-View Kanban & Cozy Sheet) → Retro LCD Focus Sanctuary → Desk Overview Full Studio View.

[![Watch 52s Momentum OS Demo Video](docs/assets/cozy-desk.png)](docs/assets/momentum-os-demo.mp4)

> **[Click here to watch or download `docs/assets/momentum-os-demo.mp4` (52s, 1440×900 with voiceover)](docs/assets/momentum-os-demo.mp4)**

| 1. Sleeping Cat Onboarding (`CatKeyboardIntro`) | 2. Cozy Marker Desk (`DeskHomeBaseView`) |
| :---: | :---: |
| ![Sparky the Cat Onboarding](docs/assets/cat-intro.png) | ![Cozy Marker Desk](docs/assets/cozy-desk.png) |
| *Nudge or drag Sparky off the keyboard into his bed, jot down today's first commitment, and enter your workspace.* | *Interactive marker-drawn desk with windowsill life-area plants, corkboard pins, momentum/urgency dials, spiral pad, 50m LCD clock, and knitted habit yarn.* |

### 3. Inline Full Studio View inside Cozy Desk (`DeskModuleRoom`)

![Cozy Desk Full Studio View](docs/assets/studio-dashboard.png)

*Switch any Cozy Desk room (`Overview`, `Tasks`, `Habits`, `Calendar`, `Focus`, `Notes`, `Charts`, `Goals`, `Awards`) between its tactile **Cozy Sheet** and **Full Studio View** right inside the marker desk frame—without leaving the Cozy Cat interface.*

---

## Why Momentum OS?

### The Problem
Traditional to-do lists and productivity trackers treat work as flat, disconnected checkboxes:
- Daily tasks live in isolation from **long-term goals**, **academic deadlines**, and **career pipelines**.
- Rigid enterprise dashboards create visual fatigue before you even start working, causing drop-off during low-energy days.
- Cloud-only tools lag offline and lock personal workflows behind slow round-trips.

### The Solution
**Momentum OS** unifies execution, reflection, and career/academic telemetry inside an **offline-first Cozy Cat Marker Desk OS** with seamless depth on demand:
1. **Cozy Marker Desk (Primary Experience)**: Start your day by moving **Sparky the Cat** off your keyboard, tending five windowsill plants (Career, Health, Academic, Finance, Creative), ticking items off a spiral notepad, knitting a habit scarf, and running 50-minute focus sprints with Web Audio brown noise.
2. **Inline Full Studio View (High-Density Command)**: Inside every Cozy Desk module sheet (`DeskModuleRoom`), toggle **`Switch to Full Studio View`** in one click to reveal 5-view task boards, a 365-day habit consistency heatmap, Recharts analytics, CGPA trajectory modeling, and a 6-stage internship pipeline—while keeping the Cozy Desk header, XP bar, AI Assistant, and bottom tray intact (plus an optional `Classic V2.5` standalone sidebar mode if preferred).

---

## Core Features Breakdown

### 1. Cozy Cat & Marker Desk Interface
- **Interactive Onboarding (`CatKeyboardIntro`)**: Hand-drawn SVG desk scene where Sparky naps on your mechanical keyboard until nudged or dragged to his bed, unlocking the `"TODAY I WILL…"` paper pad.
- **Cozy Home Base (`DeskHomeBaseView`)**:
  - **Windowsill Plant Health Indicators**: Five potted plants visually reflect `thriving`, `steady`, or `alert` status across **Career, Health, Academic, Finance, and Creative**.
  - **Corkboard Pins & Sparky AI Notes**: Live pinned deadlines, risk alerts, and conversational check-ins with Sparky.
  - **Tactile Desk Instruments**: Analog-style **Momentum** & **Urgency** gauges, hanging wall calendar, spiral To-Do pad (`+10 XP` on completion), LCD **50:00 Focus Clock**, knitted **Habit Yarn**, and a bottom room tray with built-in **Brown Noise Radio**.
- **Module Rooms (`DeskModuleRoom` — Cozy Sheet ↔ Full Studio View)**: Every room (`Overview`, `Tasks`, `Habits`, `Calendar`, `Focus`, `Notes`, `Charts`, `Goals`, `Awards`, `Settings`) opens in a tactile marker sheet and includes an inline **`Switch to Full Studio View`** toggle (plus an optional `Classic V2.5` standalone sidebar switcher).

### 2. AI Co-Pilot & Voice Capture (`/api/ai` & `/api/transcribe`)
- **Natural-Language Command Parsing (`openai/gpt-oss-120b` via Groq SDK)**: Type or speak plain English (e.g., *"Remind me to submit AI Systems paper tomorrow at 9 am urgent"*) in `AIAssistantDrawer` or `QuickAddModal` to auto-extract structured tasks, goals, habits, assignments, hackathons, or internships with ISO date resolution.
- **Resilient Offline Fallback (`LocalHeuristicAIProvider`)**: Automatically degrades gracefully when `GROQ_API_KEY` is absent or rate-limited—keeping command parsing, risk detection, and goal breakdown functional offline.
- **AI Goal Breakdown & Daily Planner**: Splits high-level goals (`breakdownGoal`) into 3–5 time-estimated actionable tasks and recommends peak focus blocks (`AIDailyPlannerWidget`).
- **Deadline Risk Analyzer (`predictRisks` / `DeadlineRiskWidget`)**: Flags upcoming assignments, hackathons, and internship deadlines based on remaining time and completion progress.
- **Whisper Voice-to-Note (`whisper-large-v3` via `/api/transcribe`)**: Record voice memos directly inside notes or Quick Add (`VoiceRecorderButton`) and transcribe them cleanly.

### 3. 5-View Task Command Center (`TasksView`)
- **Multiple Perspectives**: Switch across **List Matrix**, **6-Column Kanban** (`Todo`, `Doing`, `Blocked`, `Waiting`, `Completed`, `Cancelled`), **Gantt Timeline**, **Calendar Grid**, and **Compact Data Table**.
- **Power Workflows**: Smart buckets (`Today's Focus`, `Inbox`, `Upcoming`, `Completed Log`), priority/energy filters, `BulkActionsBar`, `Cmd+K` global `CommandPalette`, and `+` Floating Action Button.

### 4. Habit & RPG Gamification Engine (`HabitsView` & `AchievementCenterView`)
- **Full Habit Lifecycle**: Create, edit, pause, archive, duplicate, skip today, or restore habits across 10 categories with streak tracking and **Streak Freeze** tokens.
- **365-Day GitHub-Style Consistency Heatmap (`GithubHeatmap`)**: Visualizes daily execution density across the entire year.
- **RPG Progression & Soundscapes**: Earn **XP**, **Level Ups**, **Coins**, and unlockable badges (*First Step Architect, Deep Focus Pioneer, 7-Day Streak Warrior, Task Crusher*, plus Cozy Desk awards *First Task Completed, Deep Worker, Habit Weaver, Level 2 Achieved, Project Architect*), paired with procedural **Web Audio API** feedback (`soundEngine.ts`) and milestone confetti.

### 5. Student & Career Command Hubs
- **Academic Hub (`SemesterDashboardView`)**: 10-point credit-weighted **CGPA calculator & target goal**, course attendance %, assignment cards with live countdowns (`CountdownTimer`), submission links, and study heatmaps.
- **Career Hub (`CareerDashboardView`)**: **6-stage Internship Kanban Pipeline** (`Wishlist → Applied → Assessment → Interview → Offer Received → Archived`) with resume version tracking, **Hackathon Matrix** (team members, tech stack, prize pool, submission deadlines), **Competitions**, **Research Papers**, and **Certifications**.

### 6. Offline-First Hybrid Sync & Data Portability
- **Instant Local IndexedDB (`Dexie.js`)**: All 18+ domain tables persist locally in `MomentumOS_IndexedDB_v2` with an automatic `syncQueue` for offline mutations.
- **Cloud Sync (`Supabase PostgreSQL`)**: Optional authenticated multi-device sync protected by **Row Level Security (RLS)** policies on every table.
- **Data Portability**: 1-click JSON workspace backup/restore and CSV spreadsheet export (`SettingsView` & `analyticsHelpers.ts`).

---

## System Architecture & Data Flow

```mermaid
flowchart LR
    subgraph Client["Client Browser (Next.js 16 + React 19)"]
        UI_Desk["Cozy Cat Marker Desk\n(CatKeyboardIntro, DeskHomeBaseView, DeskModuleRoom)"]
        UI_Studio["Inline Full Studio & Classic V2.5\n(5-View Tasks, Habits Heatmap, Academic, Career)"]
        Store["Zustand State Engine\n(useMomentumStore & useAuthStore)"]
        Audio["Web Audio API\n(soundEngine & Brown Noise)"]
        Dexie[("Dexie.js IndexedDB\n(MomentumOS_IndexedDB_v2 + syncQueue)")]
    end

    subgraph API["Next.js App Router API Routes"]
        AI_Route["POST /api/ai\n(parseCommand, breakdownGoal, predictRisks, answerQuery)"]
        Whisper_Route["POST /api/transcribe\n(Audio FormData -> Text)"]
    end

    subgraph External["Cloud Services (Optional / Hybrid)"]
        Groq_LLM["Groq Cloud\nopenai/gpt-oss-120b"]
        Groq_Whisper["Groq Cloud\nwhisper-large-v3"]
        Supabase[("Supabase\nAuth + PostgreSQL + RLS")]
    end

    UI_Desk <--> Store
    UI_Studio <--> Store
    Store --> Audio
    Store <-->|"Instant Local Read/Write"| Dexie
    Store <-->|"Async Upsert / Offline Queue Flush"| Supabase
    UI_Studio -->|"Natural Language / Risk / Query"| AI_Route
    UI_Desk -->|"AI Assistant Drawer"| AI_Route
    UI_Studio -->|"VoiceRecorderButton"| Whisper_Route
    AI_Route -->|"Groq SDK (falls back to LocalHeuristicAIProvider)"| Groq_LLM
    Whisper_Route -->|"Groq SDK"| Groq_Whisper
```

---

## Database Entity-Relationship (ER) Diagram

> Matches the PostgreSQL schema in [`supabase/migrations/20260808_initial_schema.sql`](supabase/migrations/20260808_initial_schema.sql) (protected by `auth.uid()` Row Level Security) and mirrored locally in `src/lib/db.ts`.

```mermaid
erDiagram
    PROFILES ||--o{ PROJECTS : owns
    PROFILES ||--o{ TASKS : executes
    PROFILES ||--o{ HABITS : tracks
    PROFILES ||--o{ GOALS : pursues
    PROFILES ||--o{ COURSES : enrolls
    PROFILES ||--o{ INTERNSHIPS : applies
    PROFILES ||--o{ HACKATHONS : competes
    PROFILES ||--o{ NOTES : authors
    PROFILES ||--o{ FOCUS_SESSIONS : logs
    PROFILES ||--o{ ACHIEVEMENTS : unlocks

    PROJECTS ||--o{ TASKS : groups
    COURSES ||--o{ ASSIGNMENTS : contains

    PROFILES {
        uuid id PK
        text name
        text role
        int level
        int xp
        int coins
        int streak_days
        int momentum_score
        jsonb enabled_modules
    }

    TASKS {
        text id PK
        uuid user_id FK
        text project_id FK
        text title
        text status
        text priority
        text energy_level
        text category
        int time_estimate_minutes
        text due_date
        jsonb subtasks
    }

    HABITS {
        text id PK
        uuid user_id FK
        text title
        text category
        text frequency
        int current_streak
        int best_streak
        text status
        jsonb completion_history
    }

    GOALS {
        text id PK
        uuid user_id FK
        text title
        text horizon
        text category
        text target_date
        int progress_percent
        jsonb milestones
    }

    COURSES {
        text id PK
        uuid user_id FK
        text code
        text name
        int credits
        text grade
        int attendance_percent
    }

    ASSIGNMENTS {
        text id PK
        uuid user_id FK
        text course_id FK
        text title
        text due_date
        text status
        text priority
        int weight_percent
        int progress_percent
    }

    INTERNSHIPS {
        text id PK
        uuid user_id FK
        text company
        text role
        text status
        text apply_date
        text deadline_date
        text resume_version
    }

    HACKATHONS {
        text id PK
        uuid user_id FK
        text title
        text organizer
        text start_date
        text submission_deadline
        text status
        jsonb tech_stack
        int progress_percent
    }

    NOTES {
        text id PK
        uuid user_id FK
        text title
        text content
        text folder
        text mood
        jsonb tags
        jsonb linked_note_ids
    }
```

---

## Project Structure

```text
Momentum_OS/
├── docs/
│   ├── assets/                        # Demo video & high-res README screenshots
│   └── dev-notes/                     # Archived internal engineering logs
├── public/
│   └── manifest.json                  # PWA Web App Manifest
├── supabase/
│   └── migrations/                    # PostgreSQL schema & RLS policies
├── src/
│   ├── app/
│   │   ├── api/ai/route.ts            # Groq LLM endpoint (openai/gpt-oss-120b)
│   │   ├── api/transcribe/route.ts    # Groq Whisper endpoint (whisper-large-v3)
│   │   ├── layout.tsx                 # Root layout, metadata, providers
│   │   └── page.tsx                   # Dual-Mode OS router (Cozy Desk <-> Classic Studio)
│   ├── components/
│   │   ├── academic/                  # SemesterDashboardView, CourseModal, AssignmentModal
│   │   ├── achievements/              # AchievementCenterView & RPG Badges
│   │   ├── ai/                        # AIAssistantDrawer, DeadlineRiskWidget, AIDailyPlannerWidget
│   │   ├── analytics/                 # AnalyticsView & Recharts engines
│   │   ├── calendar/                  # CalendarView, TimeBlockGrid, DailyReviewModal
│   │   ├── career/                    # CareerDashboardView, InternshipModal, HackathonModal
│   │   ├── common/                    # Sidebar, Header, CommandPalette, KeyboardShortcutsModal
│   │   ├── dashboard/
│   │   │   ├── desk/                  # CatKeyboardIntro, DeskHomeBaseView, DeskModuleRoom, DeskDialogs
│   │   │   ├── NASAMissionControlView.tsx
│   │   │   ├── PremiumDashboardView.tsx
│   │   │   └── LifeScoreGauge.tsx
│   │   ├── focus/                     # FocusView, ForestGrid, TimerWidget
│   │   ├── goals/                     # GoalsView, GoalModal, GoalReviewRituals
│   │   ├── habits/                    # HabitsView, GithubHeatmap, GamificationCard
│   │   ├── notes/                     # NotesView, BacklinksGraph, VoiceRecorderButton
│   │   ├── projects/                  # ProjectHealthView (Burndown & Velocity)
│   │   ├── settings/                  # SettingsView (JSON/CSV export & preferences)
│   │   ├── systems/                   # SystemsView & RoutineCard
│   │   └── tasks/                     # TasksView (List, Kanban, Timeline, Calendar, Table)
│   ├── lib/
│   │   ├── db.ts                      # Dexie.js IndexedDB schema & offline syncQueue
│   │   └── supabase.ts                # Supabase client & configuration check
│   ├── store/
│   │   ├── useAuthStore.ts            # Auth state with instant local guest preview
│   │   └── useMomentumStore.ts        # Central Zustand store & hybrid persistence
│   ├── types/index.ts                 # TypeScript domain models
│   └── utils/
│       ├── aiAssistantEngine.ts       # GroqAIProvider + LocalHeuristicAIProvider fallback
│       ├── analyticsHelpers.ts        # Momentum score calculation & CSV export
│       ├── academicHelpers.ts         # 10-point credit-weighted CGPA math
│       └── soundEngine.ts             # Procedural Web Audio synthesizer
├── .env.example                       # Environment variable template
└── package.json
```

---

## Local Setup & Vercel Deployment

### 1. Clone & Install
```bash
git clone https://github.com/Haus-Nous/momentum_os.git
cd momentum_os
npm install
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env.local`:
```bash
cp .env.example .env.local
```

Populate `.env.local` as needed (all three keys are **optional** for local preview—without them, Momentum OS runs fully offline via Dexie IndexedDB and `LocalHeuristicAIProvider`):
```env
# Optional: Supabase Cloud Sync & Auth
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Optional: Groq Cloud LLM & Whisper Voice Transcription
GROQ_API_KEY=your_groq_api_key
```

> **If using Supabase**: Run the SQL migrations in [`supabase/migrations/20260808_initial_schema.sql`](supabase/migrations/20260808_initial_schema.sql) and [`supabase/migrations/20260823_fix_coins_default.sql`](supabase/migrations/20260823_fix_coins_default.sql) inside your Supabase SQL Editor to create all tables and Row Level Security policies.

### 3. Run Locally
```bash
npm run dev
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### 4. Production Build Verification
```bash
npm run build
npm run start
```

### 5. Deploy to Vercel
1. Push your fork or branch to **[https://github.com/Haus-Nous/momentum_os](https://github.com/Haus-Nous/momentum_os)**.
2. Import the repository in the **[Vercel Dashboard](https://vercel.com/new)**.
3. Add `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and `GROQ_API_KEY` under **Project Settings → Environment Variables**.
4. Click **Deploy** — Vercel automatically detects **Next.js 16 (App Router)** and builds both static pages and `/api/ai` + `/api/transcribe` serverless routes.

---

## License

Licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [`COPYING`](COPYING) for details.
