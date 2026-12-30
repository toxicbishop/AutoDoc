<p align="center">
  <img src="./public/logowithtext.svg" alt="AutoDoc" width="260" />
</p>

<p align="center">
  <strong>AI-powered A4 document builder and editor</strong><br />
  Generate, inline-edit, import PDFs, and export print-ready A4 documents from structured JSON.
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Next.js-15.5-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/Zod-4-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod 4" />
  <img src="https://img.shields.io/badge/Auth.js-v5-purple?style=flat-square" alt="Auth.js v5" />
  <img src="https://img.shields.io/badge/Database-Neon_Postgres-00E599?style=flat-square&logo=postgresql&logoColor=black" alt="Neon Postgres" />
  <img src="https://img.shields.io/badge/PDF-Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
  <img src="https://img.shields.io/badge/AI-Gemini%20%7C%20OpenRouter-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini / OpenRouter" />
</p>

---

## Overview

AutoDoc is a Next.js web application built around a single architectural principle:

> **AI generates and modifies structured JSON — never raw HTML/CSS.**
> A deterministic renderer turns the Zod-validated `DocumentSchema` into identical output for both the live browser A4 preview and exported Playwright PDFs.

```text
Prompt / PDF Import / Inline Edit
              │
              ▼
   AI Provider (Gemini | OpenRouter)
              │
              ▼
   Structured JSON (Zod-validated)
              │
              ▼
     Canonical DocumentSchema
              │
              ▼
      Deterministic Renderer
         ┌────┴────┐
         ▼         ▼
    Browser A4   Playwright
      Preview       PDF
```

## Features

- **AI Document Generation & Editing** — Create full documents from prompts and apply targeted natural-language edits via a pluggable `AIProvider` (`gemini` or `openrouter`).
- **Visual A4 Canvas Editor** — Live portrait/landscape A4 preview with inline text editing, section toolbars, component palette, properties inspector, and raw JSON panel.
- **PDF Import with Fidelity Checks** — Upload a PDF file (up to 20 MB) or provide a URL to extract text using `pdfjs-dist`, convert it into structured JSON, and check fidelity against the source document.
- **Deterministic PDF Export** — Render documents server-side through Playwright/Chromium with configurable margins, headers, logos, footers, and page numbers.
- **Rich Document Schema** — Supports `text` (`heading`, `subheading`, `body`), `field`, `image`, `divider`, `bulletList`, `table`, `section`, and `pageBreak` elements with per-role typography and theming (`mm` physical units).
- **Auth & Persistent Projects** — Auth.js v5 authentication (Google OAuth + email/password credentials with `bcryptjs`) backed by Neon Serverless Postgres with auto-initialized `users` and `projects` tables.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 15 (App Router, Turbopack), React 19, TypeScript 5 |
| Styling & Motion | Tailwind CSS 4, GSAP, Motion, Lenis |
| Validation | Zod 4 |
| AI Providers | Google Gemini, OpenRouter |
| PDF Import / Export | `pdfjs-dist`, Playwright (Chromium) |
| Auth | Auth.js (`next-auth` v5 beta), Google OAuth, Credentials (`bcryptjs`) |
| Database | Neon Serverless Postgres (`@neondatabase/serverless`) |

## Getting Started

### Prerequisites

- **Node.js** 20+
- **npm**
- **Neon Postgres** database URL
- **Gemini** or **OpenRouter** API key
- **Playwright Chromium** (for PDF export)

### Installation

```bash
git clone https://github.com/toxicbishop/AutoDoc.git
cd AutoDoc
npm install
npx playwright install chromium
```

### Environment Variables

Copy [.env.example](./.env.example) to `.env.local` and fill in the values:

```bash
cp .env.example .env.local
```

| Variable | Required | Description |
| --- | --- | --- |
| `AI_PROVIDER` | Yes | `gemini` (default) or `openrouter` |
| `GEMINI_API_KEY` | When using Gemini | Google Gemini API key |
| `GEMINI_MODEL` | When using Gemini | Default: `gemini-3.6-flash` |
| `OPENROUTER_API_KEY` | When using OpenRouter | OpenRouter API key |
| `OPENROUTER_MODEL` | When using OpenRouter | Default: `google/gemini-3.6-flash` |
| `DATABASE_URL` | Yes | Neon Postgres connection string |
| `AUTH_SECRET` | Yes | Auth.js secret (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`) |
| `AUTH_GOOGLE_ID` | Optional | Google OAuth client ID |
| `AUTH_GOOGLE_SECRET` | Optional | Google OAuth client secret |

> Database tables (`users` and `projects`) are created automatically by `ensureSchema()` on first use.

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Next.js dev server with Turbopack |
| `npm run build` | Build production bundle with Turbopack |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

## API Routes

| Route | Purpose |
| --- | --- |
| `/api/ai/generate` | Generate a structured `DocumentSchema` from a prompt |
| `/api/ai/edit` | Apply natural-language edits to an existing document |
| `/api/pdf` | `POST` a document JSON payload to export a Playwright-rendered PDF |
| `/api/pdf/import` | `POST` a PDF file (≤ 20 MB) or URL to import into `DocumentSchema` |
| `/api/projects` | List and create user projects |
| `/api/projects/[id]` | Read, update, and delete a project |
| `/api/auth/signup` | Register a credentials user account |
| `/api/auth/[...nextauth]` | Auth.js handlers |

## Project Structure

```text
src/
├── app/
│   ├── api/                 # AI, PDF import/export, projects, and auth routes
│   ├── editor/[id]/         # Document editor workspace
│   ├── profile/             # User profile page
│   ├── signin/              # Sign in / sign up page
│   └── page.tsx             # Authenticated projects home
├── components/
│   ├── auth/                # Sign-in UI
│   ├── document/            # A4 canvas, elements, inline editing, section toolbar
│   ├── editor/              # AI, Generate, Properties, Components, JSON panels & modals
│   ├── hero/                # Parallax hero component
│   ├── profile/             # Profile menu and page
│   ├── projects/            # Projects dashboard and previews
│   └── ui/                  # Shared UI primitives
├── domain/
│   ├── schema.ts            # Canonical Zod DocumentSchema and element types
│   ├── typography.ts        # Typography helpers
│   └── validation.ts        # Parsing and validation helpers
├── lib/                     # DB, auth env, fonts, animation, and hooks
├── server/
│   ├── ai/                  # AIProvider, GeminiProvider, OpenRouterProvider
│   ├── import/              # PDF extraction and fidelity verification
│   └── renderer/            # Deterministic HTML/CSS renderer & Playwright PDF export
└── auth.ts                  # Auth.js v5 configuration
```

## License

This project is licensed under the [MIT License](./LICENSE).
