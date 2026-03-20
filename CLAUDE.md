# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm test             # Run all tests (Vitest)
npm run lint         # ESLint

# Database
npm run setup        # Install deps + generate Prisma client + run migrations
npm run db:reset     # Reset SQLite database (destructive)
```

To run a single test file:
```bash
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx
```

## Environment

Requires `ANTHROPIC_API_KEY` in `.env`. Without it, the app falls back to a mock provider that returns a static component instead of AI generation.

## Architecture

UIGen is a Next.js 15 (App Router) application that lets users generate React components via Claude AI. The core loop: user submits a prompt → `/api/chat` streams a response → Claude uses file tools to write component code → the virtual filesystem updates → iframe re-renders the live preview.

### Key Abstractions

**Virtual File System** (`src/lib/file-system.ts`)
All generated code lives in an in-memory `VirtualFileSystem` instance — no disk writes. It's serialized as JSON and persisted to the database (in `Project.data`) for authenticated users.

**Contexts** (`src/lib/contexts/`)
- `FileSystemContext` — holds the VFS state and exposes file operations to all components
- `ChatContext` — holds chat messages and drives the streaming AI call

**AI Integration** (`src/app/api/chat/`)
Uses Vercel AI SDK (`streamText`) with Anthropic as the provider. Claude acts as an agent with two tools:
- `str_replace_editor` — create or edit file content via string replacement
- `file_manager` — rename/delete files and directories

The system prompt lives in `src/lib/prompts/generation.tsx` and instructs Claude to produce single-file React components with Tailwind.

**Authentication** (`src/lib/auth.ts`, `src/middleware.ts`)
JWT in HTTP-only cookies via `jose`. Anonymous users can generate components but nothing is persisted. Registered users get projects saved to SQLite via Prisma.

### Database Schema (Prisma/SQLite)

See [prisma/schema.prisma](prisma/schema.prisma) for the authoritative schema. Key points:
- `User`: id, email, hashed password
- `Project`: id, name, nullable `userId`, `messages` (JSON string), `data` (JSON string for VFS state)

### UI Layout

The main page (`src/app/[projectId]/`) renders resizable panels: **Chat** (left) | **Preview/Code** (right). The right panel toggles between a live iframe preview and a Monaco-based code editor with a file tree.

### Testing

Tests use Vitest + jsdom. Test files are in `__tests__/` subdirectories next to the components they test.
