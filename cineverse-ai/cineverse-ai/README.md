# CineVerse AI

Discover your perfect movie with AI. Natural-language search, mood-based discovery, a
personality quiz, AI-explained recommendations, and more — built on Next.js, Prisma, TMDb, and
OpenAI.

## Status

This is under active build-out via chat with Claude. Current milestone: **project foundation +
landing page**. See the running feature checklist at the bottom of this file.

## Getting started

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Configure environment variables**

   ```bash
   cp .env.example .env.local
   ```

   Fill in:
   - `NEXTAUTH_SECRET` — generate with `openssl rand -base64 32`
   - `TMDB_API_KEY` — free key from https://www.themoviedb.org/settings/api
   - `OPENAI_API_KEY` — from https://platform.openai.com/api-keys
   - (optional) `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` for Google sign-in

3. **Set up the database** (SQLite, zero config)

   ```bash
   npm run db:push
   ```

4. **Run the dev server**

   ```bash
   npm run dev
   ```

   Visit http://localhost:3000

## Tech stack

Next.js 14 (App Router) · TypeScript · Tailwind CSS · shadcn/ui primitives · Framer Motion ·
Prisma + SQLite · Auth.js · TMDb API · OpenAI (gpt-4o-mini) · React Query · Zod · React Hook Form

## Project structure

```
src/
  app/            # App Router pages & API routes
  components/
    ui/           # shadcn-style primitives (button, sonner, ...)
    landing/      # marketing page sections
  lib/            # prisma client, tmdb client, ai engine, auth config, utils
  types/          # shared TypeScript types
prisma/
  schema.prisma   # full data model
```

## Feature checklist

- [x] Project scaffold, design tokens, Prisma schema
- [x] TMDb integration layer (`src/lib/tmdb.ts`)
- [x] AI engine — NL search parsing, recommendation explanations, taste profiles, quiz
      archetypes, comparisons, chat (`src/lib/ai.ts`)
- [x] Auth.js configuration (credentials + optional Google)
- [x] Landing page
- [ ] Authentication pages (login/register) + onboarding
- [ ] Dashboard
- [ ] AI natural-language search page
- [ ] Movie details page
- [ ] Mood-based recommendations
- [ ] Personality quiz flow
- [ ] Watchlist / Favorites / Collections
- [ ] Hidden gems
- [ ] Country & genre explorers
- [ ] Actor & director pages
- [ ] Streaming availability
- [ ] AI chat assistant
- [ ] Reviews
- [ ] User profiles & settings
- [ ] Notifications
- [ ] Admin panel
