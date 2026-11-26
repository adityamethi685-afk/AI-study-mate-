# AI StudyMate

**AI StudyMate** is a modern, responsive, AI-powered educational SaaS platform built for undergraduate and engineering students using **Next.js (App Router)**, **React**, **TypeScript**, **Tailwind CSS**, **Google Gemini API**, and **Supabase**.

---

## Features

1. **Dashboard (`/`)**
   - Welcome banner, real-time study session counters, quiz stats, learning progress bar, recent activity feed, upcoming planner tasks, and quick tool cards.
2. **AI Study Chatbot (`/chat`)**
   - Multi-turn academic tutor powered by Google Gemini (`@google/genai`), supporting follow-up questions, starter prompts, Markdown rendering, and session history.
3. **Notes Summarizer (`/summarizer`)**
   - Paste lecture notes and generate structured study guides with an overview, key takeaways, organized topic sections, and key terms—with Copy & Clear controls.
4. **AI Quiz Generator (`/quiz`)**
   - Choose question count (3, 5, 10) and difficulty (Easy, Medium, Hard) to generate multiple-choice quizzes, submit answers, view instant scores, and read explanations.
5. **Smart Flashcards (`/flashcards`)**
   - Generate question/answer flashcard decks with 3D CSS flip animations, hints, mastery tracking, shuffle mode, and keyboard shortcuts (`Space`, `←`, `→`).
6. **Smart Study Planner (`/planner`)**
   - Add tasks with subject, due date, priority, and description; filter by All / Upcoming / Completed; mark tasks complete.
7. **Progress Tracker (`/progress`)**
   - Displays real statistics derived from actual user activity (quiz score bar chart, module completion bars, and quiz history table).

---

## Project Structure

```text
ai-studymate/
├── .env.example                 # Template for API keys
├── supabase/
│   └── schema.sql               # PostgreSQL tables & RLS policies for Supabase
└── src/
    ├── app/
    │   ├── api/
    │   │   ├── chat/route.ts        # Server-side Gemini chatbot endpoint
    │   │   ├── flashcards/route.ts  # Server-side flashcard generator endpoint
    │   │   ├── health/route.ts      # Safe config check (never exposes keys)
    │   │   ├── quiz/route.ts        # Server-side MCQ quiz generator endpoint
    │   │   └── summarize/route.ts   # Server-side structured notes summarizer
    │   ├── chat/page.tsx
    │   ├── flashcards/page.tsx
    │   ├── planner/page.tsx
    │   ├── progress/page.tsx
    │   ├── quiz/page.tsx
    │   ├── settings/page.tsx
    │   ├── summarizer/page.tsx
    │   ├── globals.css
    │   ├── layout.tsx
    │   └── page.tsx                 # Dashboard
    ├── components/
    │   ├── AppShell.tsx             # Sidebar + mobile responsive navigation
    │   ├── MarkdownRenderer.tsx     # Safe Markdown formatting for AI chat
    │   └── SetupAlert.tsx           # Clear banner if GEMINI_API_KEY is missing
    ├── context/
    │   └── StudyContext.tsx         # Shared state + LocalStorage / Supabase sync
    ├── lib/
    │   ├── gemini.ts                # Server-only Google Gen AI SDK wrapper
    │   ├── storage.ts               # LocalStorage & Supabase persistence helpers
    │   └── supabase.ts              # Optional Supabase client initialization
    └── types/
        └── study.ts                 # Shared TypeScript interfaces
```

---

## Running Locally (Step-by-Step for Beginners)

### 1. Prerequisites
- **Node.js 20+** installed (`node -v`)
- A free **Google Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey)

### 2. Install Dependencies
Open a terminal inside the `ai-studymate` folder and run:
```bash
npm install
```

### 3. Configure Environment Variables
1. Copy `.env.example` to `.env.local`:
   - Windows PowerShell: `Copy-Item .env.example .env.local`
   - Mac/Linux: `cp .env.example .env.local`
2. Open `.env.local` and paste your Gemini API key:
   ```env
   GEMINI_API_KEY=your_actual_gemini_api_key_here
   GEMINI_MODEL=gemini-3.5-flash
   ```
   > **Security note:** Never put `GEMINI_API_KEY` in frontend files or commit `.env.local` to GitHub.

### 4. (Optional) Configure Supabase for Cloud Auth & Database
AI StudyMate works immediately out of the box using browser `localStorage` for planner tasks, flashcards, and progress. To enable cloud accounts and PostgreSQL persistence:
1. Create a free project at [supabase.com](https://supabase.com).
2. Open **SQL Editor** in your Supabase dashboard, paste the contents of `supabase/schema.sql`, and click **Run**.
3. Copy your **Project URL** and **anon public key** from **Settings → API** into `.env.local`:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key_here
   ```
4. Visit **Setup & Account** in the app sidebar to sign up or sign in.

### 5. Start the Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Testing & Verification Commands
```bash
npm run typecheck   # Verify TypeScript types
npm run lint        # Run ESLint checks
npm run build       # Create production build
```

---

## Deploying to Vercel (Free Hosting)
1. Push your `ai-studymate` folder to a GitHub repository (make sure `.env.local` is ignored by `.gitignore`).
2. Go to [vercel.com](https://vercel.com), import your GitHub repository, and keep the default **Next.js** framework settings.
3. Under **Environment Variables**, add:
   - `GEMINI_API_KEY`
   - `GEMINI_MODEL` (optional, e.g. `gemini-3.5-flash`)
   - `NEXT_PUBLIC_SUPABASE_URL` & `NEXT_PUBLIC_SUPABASE_ANON_KEY` (if using Supabase)
4. Click **Deploy**.
