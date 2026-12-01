# Coding Standards & Streaming Protocol Rules

## 1. Backend TypeScript & ESM Conventions
- `backend/` uses native ES Modules (`"type": "module"`).
- Always include explicit `.js` extensions on relative internal imports in `backend/src/` (e.g., `import { logger } from "./lib/logger.js"`).
- Avoid untyped `any` wherever a Zod schema or explicit TypeScript interface can be declared.
- Maintain cascading AI fallback in `backend/src/ai/ModelManager.ts` (Groq Cloud primary → Local Ollama fallback).

## 2. Server-Sent Events (SSE) Streaming Protocol
- Chat streaming endpoints MUST set:
  - `Content-Type: text/event-stream`
  - `Cache-Control: no-cache`
  - `Connection: keep-alive`
- Emit token payloads strictly as:
  ```text
  data: {"token": "..."}\n\n
  ```
- Always terminate streams cleanly with:
  ```text
  data: [DONE]\n\n
  ```
  followed by `res.end()`, including error handling in `catch` blocks.

## 3. Frontend React 19 & Tailwind CSS v4
- Use Tailwind CSS v4 utility classes for layout, spacing, typography, and theme states.
- All interactive states (`loading`, `streaming`, `disabled`, `error`, `empty`) must be visually clear and accessible.
- In `client/src/components/chat/ChatDrawer.tsx`, decode SSE chunks with `TextDecoder({ stream: true })`, prevent duplicate submissions during streaming, and maintain auto-scroll.

## 4. Verification Before Finishing Changes
- Verify backend TypeScript build: `npm run build --prefix backend`
- Verify frontend build: `npm run build --prefix client`
