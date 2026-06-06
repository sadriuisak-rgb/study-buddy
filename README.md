# StudyBuddy AI

An AI-powered study assistant built with Next.js (Pages Router), Prisma, NextAuth, and OpenAI.

## Features

- File upload with automatic text chunking + embeddings (RAG)
- AI chat that answers using your uploaded materials (streaming)
- AI-generated study notes / summaries
- AI-generated multiple-choice quizzes with auto grading
- AI-generated flashcards with SM-2 spaced repetition
- Study analytics dashboard
- Email + password authentication (NextAuth credentials)

## Tech stack

- **Framework:** Next.js 16 (Pages Router)
- **Database:** PostgreSQL via Prisma
- **Auth:** NextAuth (credentials, JWT sessions)
- **AI:** OpenAI (chat + embeddings)
- **Styling:** Tailwind CSS

## Project structure

```
prisma/schema.prisma        Database models
src/lib/                    prisma, openai, embeddings, auth, session, client helpers
src/pages/api/              API routes (files, notes, chat, tests, flashcards, analytics)
src/pages/                  UI pages (dashboard, notes, chat, tests, flashcards, login)
src/components/             Layout, FileUploader, AIChat
src/styles/globals.css      Global styles
```

## Setup

1. Install dependencies:

   ```bash
   pnpm install
   ```

2. Copy `.env.example` to `.env` and fill in your values:

   ```bash
   cp .env.example .env
   ```

   You need a PostgreSQL `DATABASE_URL`, a `NEXTAUTH_SECRET`, and an `OPENAI_API_KEY`.

3. Push the database schema:

   ```bash
   pnpm db:push
   ```

4. Run the dev server:

   ```bash
   pnpm dev
   ```

Open http://localhost:3000, create an account, and start studying.

## Notes

- Embeddings are stored as JSON and similarity search is done in-memory with cosine
  similarity. For large datasets, switch to `pgvector` for better performance.
- File text extraction currently supports plain-text formats (.txt, .md, .csv).
  Add a PDF/DOCX parser in `src/pages/api/files/upload.ts` if you need richer inputs.
