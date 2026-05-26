# Sprndwise AI

Sprndwise AI is a Next.js 15 full-stack SaaS app for auditing AI tool spend across ChatGPT, Claude, Cursor, GitHub Copilot, Gemini, OpenAI API, Anthropic API, and Windsurf.

## Stack

- Next.js 15 App Router, TypeScript, Tailwind CSS
- shadcn/ui-style primitives
- React Hook Form and Zod
- Supabase for audits, reports, users, and leads
- OpenAI API for a personalized audit summary, with fallback handling
- Vitest for audit-engine tests

## Getting started

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

## Environment

OpenAI and Supabase are optional for local demos. Without them, the audit engine still runs and lead/report storage returns graceful fallback responses.

```bash
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
NEXT_PUBLIC_SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Supabase

Run `supabase/schema.sql` in your Supabase SQL editor. The app writes audits to `audits`, generated report payloads to `reports`, and lead captures to `leads`.

## Scripts

```bash
npm run dev
npm run lint
npm test
npm run build
```
