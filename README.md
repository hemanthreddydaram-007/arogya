# Arogya (Health Copilot)

Multilingual (English, Telugu, Hindi) patient health portal built with **Next.js 16**, **React 19**, **Tailwind CSS v4**, **Supabase** (Auth + Postgres), and the **Google Gemini API** (`@google/generative-ai`).

Users can upload or capture photos of medical documents (prescriptions, lab reports, discharge summaries), review AI-extracted clinical findings before saving them, track biomarker trends and medications, manage medicine reminders with browser/audio alerts, print a doctor-visit summary, chat with a record-grounded AI assistant (with Web Speech API voice input), and walk through a demo ABDM/ABHA linking flow with HL7 FHIR R4 JSON export.

---

## Repository Structure

```text
arogya/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── chat/route.ts       # POST /api/chat — grounded Q&A + reminder creation action
│   │   │   └── extract/route.ts    # POST /api/extract — document/image clinical extraction
│   │   ├── globals.css
│   │   ├── layout.tsx              # Root layout (still has default Next.js metadata)
│   │   ├── page.tsx                # Main Health Copilot dashboard (6 tabs)
│   │   └── favicon.ico
│   ├── components/
│   │   ├── AbhaModal.tsx           # Simulated ABDM/ABHA linking wizard + FHIR R4 bundle export
│   │   ├── AuthModal.tsx           # Supabase email/password sign-in & sign-up modal
│   │   └── ConfirmModal.tsx        # Human-in-the-loop review modal before saving records
│   └── lib/
│       └── supabaseClient.ts       # Browser/shared Supabase client (anon key)
├── public/                         # Default Next.js SVG assets
├── package.json                    # Package name: "health-copilot" (uses --webpack)
├── package-lock.json
├── next.config.ts
├── tsconfig.json
├── eslint.config.mjs
├── postcss.config.mjs
├── check_models.js                 # Utility that tests Gemini models and rewrites API routes
├── fix_models.js                   # Utility that replaces gemini-1.5-flash with -latest
├── update_page.js                  # Legacy script that overwrites src/app/page.tsx
├── AGENTS.md
└── CLAUDE.md
```

> **Note:** Seven 0-byte files also exist in the repository root (`setActiveTab(tab.id)}`, `setInputPrompt(e.target.value)}`, `setIsListening(false)`, `setIsListening(true)`, `setSelectedMarker(e.target.value)}`, `setShowConfirmModal(false)}`, and `toggleReminder(r.id`) — likely accidental shell-redirection artifacts.

---

## Key Features

- **Document & Camera Ingestion (`POST /api/extract`):** Reads uploaded files or camera captures as base64 and prompts Gemini (`gemini-3.1-flash-lite`, fallback `gemini-3.5-flash-lite`) for structured JSON covering document metadata, plain and technical summaries, abnormal/normal lab findings, numeric biomarkers, reconciled medications, red-flag warnings, diet/lifestyle notes, and doctor questions.
- **Human-in-the-Loop Review (`ConfirmModal`):** Presents extracted summary, lab markers, medication plan, and warnings in 4 tabs before committing rows to Supabase (`documents`, `biomarkers`, `medications`, and `audit_logs`).
- **6-Tab Patient Dashboard (`src/app/page.tsx`):**
  1. **Overview** — counts, ABDM banner, recent summaries, daily medicine alarms.
  2. **Medical Timeline** — chronological view of saved documents.
  3. **Prescriptions** — active/discontinued medication cards.
  4. **Lab Trends** — filterable Recharts area chart (requires 2+ readings per marker).
  5. **Doctor Summary** — printable consultation brief (`window.print()`).
  6. **Health Copilot** — multilingual chat with Web Speech API voice input and reminder scheduling via `ACTION:CREATE_REMINDER|Title|Time`.
- **Medicine Reminders:** Polls every 5 seconds in the browser, plays a synthesized Web Audio API chime, shows an in-app banner, and fires a Web Notification when permitted.
- **ABDM / ABHA Demo & FHIR R4 Export (`AbhaModal`):** 4-step sandbox UI (consent -> ABHA/Aadhaar/Mobile input -> OTP -> identity card & client-side HL7 FHIR R4 `Bundle` JSON copy/download).

---

## Prerequisites

- **Node.js** & **npm**
- A **Supabase** project with Email/Password Auth enabled
- A **Google Gemini API key** (`GEMINI_API_KEY`)

---

## Environment Variables

Create `.env.local` in the repository root (ignored by `.gitignore`):

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
GEMINI_API_KEY=your_gemini_api_key
```

---

## Supabase Tables Referenced

No SQL migration files are included in the repository. The code queries and writes to the following tables:

| Table | Key Columns Used |
|---|---|
| `profiles` | `id`, `name`, `blood_group`, `age`, `gender`, `allergies` |
| `documents` | `id`, `user_id`, `doc_type`, `record_date`, `doctor_name`, `plain_summary`, `technical_summary`, `questions` |
| `biomarkers` | `user_id`, `document_id`, `marker_name`, `value`, `unit`, `status`, `test_date` |
| `medications` | `user_id`, `name`, `dosage`, `frequency`, `duration`, `status` |
| `reminders` | `id`, `user_id`, `title`, `time`, `completed` |
| `audit_logs` | `user_id`, `action`, `resource` |

---

## Running Locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Available scripts in `package.json`:
- `npm run dev` — `next dev --webpack`
- `npm run build` — `next build --webpack`
- `npm run start` — `next start`

---

## API Routes

### `POST /api/extract`

- **Request JSON:** `{ base64Data: string, mimeType: string, targetLanguage?: "en" | "te" | "hi" }`
- **Response:** Parsed clinical summary JSON (`docType`, `recordDate`, `doctorName`, `primaryDiagnosis`, `plainSummary`, `technicalSummary`, `abnormalFindings`, `normalFindings`, `biomarkers`, `medications`, `redFlagWarnings`, `lifestyleAndDiet`, `questionsForDoctor`).
- Configured with `export const maxDuration = 60`.

### `POST /api/chat`

- **Request JSON:** `{ message: string, language?: "en" | "te" | "hi" }` (`page.tsx` also sends `userId`, which the route currently ignores — see notes below).
- **Response:** `{ reply: string, actionTaken?: string }`.
- Parses `ACTION:CREATE_REMINDER|Title|Time` from the model output and inserts a row into `reminders`.

---

## Known Notes & Caveats

- **Unscoped server-side queries in `POST /api/chat`:** Although `src/app/page.tsx` passes `userId`, `src/app/api/chat/route.ts` does not read it, queries `documents`/`biomarkers`/`medications`/`reminders` using the anon Supabase client without a `user_id` filter, and inserts new reminders without `user_id`. Fix this and verify Supabase RLS policies before using with multiple users or real health data.
- **ABDM/ABHA modal is a simulation:** `AbhaModal.tsx` uses client-side `setTimeout` delays, accepts any 6-digit OTP, and displays a hardcoded sample ABHA address (`hemanth@abdm`). It does not integrate with the real NHA/ABDM APIs.
- **Gemini model IDs:** Both API routes reference `gemini-3.1-flash-lite` (fallback `gemini-3.5-flash-lite`). Verify these match models enabled for your API key; you can test candidates with `node check_models.js` (note: it rewrites both route files when a model succeeds).
- **Do not run `update_page.js`:** It overwrites `src/app/page.tsx` with an older, unscoped version of the dashboard.
- **Stray files & defaults:** Seven 0-byte root files exist from shell redirection accidents, `src/app/layout.tsx` still uses `Create Next App` metadata, and no SQL migrations, `.env.example`, or automated tests are committed.
- **Auth callback minor quirk:** `AuthModal` calls `onSuccess={() => fetchDashboardData(sessionUser)}` before React state updates, though `onAuthStateChange` triggers a refresh afterward.
