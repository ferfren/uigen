# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install, generate Prisma client, and run migrations
npm run setup

# Development server (Next.js with Turbopack)
npm run dev

# Run tests
npm test

# Run a single test file
npx vitest run src/lib/__tests__/some.test.ts

# Lint
npm run lint

# Build for production
npm run build

# Reset database
npm run db:reset
```

## Environment

Requires `ANTHROPIC_API_KEY` in `.env`. The app runs without it using a mock provider that returns static code.

## Architecture

UIGen is an AI-powered React component generator with live preview. Users describe components in a chat, Claude generates/edits them, and a live preview renders the result in an iframe.

### Three-Panel UI

`src/app/main-content.tsx` is the root UI component — a `ResizablePanelGroup` split into:
- **Left (35%)**: Chat panel (`ChatInterface`)
- **Right (65%)**: Toggle between live Preview (`PreviewFrame`) and Code view (`FileTree` + `CodeEditor`)

Both panels share state via two React contexts:
- `FileSystemProvider` — wraps the virtual file system
- `ChatProvider` — wraps messages and streaming state

### Virtual File System

`src/lib/file-system.ts` implements an in-memory tree (no disk writes). The preview iframe reads files from this virtual FS via `FileSystemContext`. Claude's tools write to it via the chat API route.

### Chat API & Tools

`src/app/api/chat/route.ts` is the core streaming endpoint. It calls `streamText` (Vercel AI SDK) with two tools Claude uses to produce output:
- `str_replace_editor` (`src/lib/tools/str-replace.ts`) — edits existing files
- `file_manager` (`src/lib/tools/file-manager.ts`) — creates and deletes files

The route uses `src/lib/provider.ts` to select between the real Anthropic model and a mock provider. Max steps: 40 (Claude), 4 (mock).

### Auth & Persistence

- JWT sessions via `jose`, stored in cookies, 7-day expiry (`src/lib/auth.ts`)
- `src/middleware.ts` protects routes
- Prisma with SQLite stores `User`, `Project` (with serialized messages and virtual FS snapshot)
- Server actions in `src/actions/` handle project CRUD
- On chat completion, the API route persists the full conversation and file state to the DB

### JSX Transform

`src/lib/transform/` handles transpiling generated JSX for the live preview iframe (running in the browser, not Node).

### Prompts

`src/lib/prompts/` contains the system prompt(s) sent to Claude for component generation.

## Key Conventions

- Path alias `@/*` maps to `src/*`
- UI primitives come from shadcn/ui (New York style) in `src/components/ui/`
- Tailwind CSS v4 with PostCSS
- Tests use Vitest + jsdom + Testing Library
