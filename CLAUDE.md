# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude generates them into a virtual file system (no disk writes), rendered live in a sandboxed iframe.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, migrate DB
npm run dev          # Dev server with Turbopack
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest unit tests
npm run db:reset     # Reset database (destructive)
```

Run a single test file:
```bash
npx vitest run src/components/chat/__tests__/MessageInput.test.tsx
```

## Architecture

### Data Flow

1. User types in chat → `MessageInput` component
2. `ChatProvider` (context) sends message to `/api/chat` via Vercel AI SDK
3. API route streams Claude responses with tool calls
4. Two tools handle file operations:
   - `str_replace_editor` (`lib/tools/str-replace.ts`): create, view, str_replace, insert, undo_edit
   - `file_manager` (`lib/tools/file-manager.ts`): rename, delete
5. `VirtualFileSystem` class (`lib/file-system.ts`) applies changes in memory
6. `PreviewFrame` transforms JSX via Babel Standalone and renders in sandboxed iframe
7. Projects persist messages + serialized file system as JSON strings in SQLite

### Key Directories

- `src/app/api/chat/route.ts` — Main generation endpoint; configures Claude with system prompt and tools
- `src/lib/prompts/generation.tsx` — System prompt defining rules for AI (entry point must be `/App.jsx`, use Tailwind, use `@/` imports)
- `src/lib/contexts/` — `chat-context.tsx` (AI interaction + message history) and `file-system-context.tsx` (virtual FS state + selected file)
- `src/lib/file-system.ts` — `VirtualFileSystem` class; all file ops go through this
- `src/components/preview/PreviewFrame.tsx` — Compiles JSX in-browser with Babel, renders in iframe
- `src/actions/` — Next.js server actions for auth and project CRUD
- `src/app/[projectId]/page.tsx` — Dynamic project view (main working page)

### UI Layout

Three-panel resizable layout in `main-content.tsx`:
- **Left (35%)**: Chat (message history + input)
- **Right (65%)**: Tabs → Preview (iframe) or Code (FileTree 30% + Monaco Editor 70%)

### Provider / API Key

- `lib/provider.ts` switches behavior based on `ANTHROPIC_API_KEY` env var
- With key: uses real Claude (`claude-haiku-4-5`)
- Without key: `MockLanguageModel` returns static example code

### Auth & Data

- JWT sessions via HTTP-only cookies (Jose library)
- Prisma + SQLite; schema in `prisma/schema.prisma`
- Anonymous users: work stored in localStorage; converted to project on sign-up
- Protected routes handled in `middleware.ts`

### Path Alias

`@/*` resolves to `./src/*` (configured in `tsconfig.json`).
