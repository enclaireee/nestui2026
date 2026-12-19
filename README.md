# NEST UI 2026

Registration, competition, and admin platform for **NEST UI 2026**, built with **Next.js 16**, **TypeScript**, **Tailwind CSS**, and **Supabase**.

**Live:** [nestui.vercel.app](https://nestui.vercel.app)

---

## Features

- **Public Event Site** — Landing page, branding, SEO metadata (`sitemap.ts`, `robots.ts`, Open Graph & Twitter images), and responsive animations with Framer Motion
- **Authentication & Protected Routes** — Supabase Auth session handling across client, server, and middleware (`app/auth`, `app/protected`)
- **Competition Registration** — Structured multi-competition registration backed by Postgres enums and Row Level Security (RLS)
- **Admin Panel** — Dedicated `/admin` dashboard for reviewing and managing participant submissions

## Tech Stack

- **Framework:** Next.js 16 (App Router, Turbopack), React, TypeScript
- **Styling & Motion:** Tailwind CSS, Framer Motion, Lucide React
- **Backend & Auth:** Supabase (`@supabase/supabase-js`, `@supabase/ssr`) with Postgres RLS
- **Deployment:** Vercel

## Quick Start

```bash
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

### Environment Variables

This project uses Supabase's **new API key system** (`sb_publishable_…` / `sb_secret_…`). Configure your local `.env.local` with the Supabase URL and keys documented in [`BACKEND.md`](BACKEND.md) before running auth, registration, or admin flows.

### Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the production bundle |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint across the repository |

## Project Structure

```text
nestui2026/
├── app/
│   ├── admin/         # Admin review dashboard
│   ├── auth/          # Authentication routes & callbacks
│   ├── branding/      # Branding assets/page
│   ├── protected/     # Authenticated participant area
│   └── page.tsx       # Public landing page
├── components/        # Reusable UI and section components
├── lib/               # Supabase clients (client/server/proxy) & helpers
└── *.md               # Architecture, backend SQL, testing, and audit docs
```

## Documentation

| Document | Contents |
| :--- | :--- |
| [`BACKEND.md`](BACKEND.md) | Step-by-step Supabase SQL setup (extensions, enums, tables, RLS policies) |
| [`DESIGN.md`](DESIGN.md) | Registration system and admin panel architecture design |
| [`TESTING.md`](TESTING.md) | Testing checklist and verification steps |
| [`AUDIT.md`](AUDIT.md) | Technical audit notes |
| [`GUIDEBOOK-AUDIT.md`](GUIDEBOOK-AUDIT.md) | Alignment check against event guidebook requirements |
| [`MOBILE-AUDIT.md`](MOBILE-AUDIT.md) | Mobile responsiveness audit |
| [`BESTPRACTICE.md`](BESTPRACTICE.md) | Project engineering conventions |
