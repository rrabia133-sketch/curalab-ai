# CuraLab AI - Agent Workspace Guidelines (AGENTS.md)

## 1. Project Overview & Architecture
CuraLab AI is a clinical laboratory intelligence platform that enables patients and clinicians to upload digital lab reports (PDFs or slip images), extract structured biomarkers, compute health balance scores, and interact with a grounded Clinical RAG Assistant.

### Tech Stack:
- **Frontend (`client/`)**: React 19, Vite, Tailwind CSS v4, Lucide Icons, Framer Motion, Zustand, Recharts.
- **Backend (`backend/`)**: Node.js, Express.js (ESM), TypeScript, Multer, Zod, Pino Logger.
- **AI Engine (`backend/src/ai/`)**:
  - Primary Tier: Groq Cloud (Llama-3.3-70B, Vision AI).
  - Fallback Tier: Local Ollama (Offline clinical LLM fallback).
- **Database & Auth**: Supabase PostgreSQL and Supabase Auth (JWT verification).

---

## 2. Directory Structure & Key Modules
```
curalab-ai/
├── backend/
│   ├── src/
│   │   ├── ai/
│   │   │   ├── AnalysisAgent.ts    # Extraction orchestration & fact-checking
│   │   │   ├── biomarkerSchema.ts  # Zod schema definitions for lab metrics
│   │   │   └── ModelManager.ts     # Groq & Ollama cascading AI engine
│   │   ├── lib/
│   │   │   ├── logger.ts           # Pino multi-stream audit logging
│   │   │   ├── sanitizer.ts        # PHI redaction & data hygiene
│   │   │   └── supabase.ts         # Supabase client instantiation
│   │   ├── middleware/
│   │   │   ├── auth.ts             # Supabase Bearer token verification
│   │   │   ├── fileValidator.ts    # Magic-byte and MIME validation
│   │   │   ├── promptGuard.ts      # OWASP prompt injection & jailbreak prevention
│   │   │   ├── rateLimiter.ts      # API abuse protection
│   │   │   └── requestLogger.ts    # Correlation ID and HTTP audit logs
│   │   ├── services/
│   │   │   ├── ocrService.ts       # Text extraction via unpdf & tesseract
│   │   │   └── ragService.ts       # Document chunking & keyword/vector retrieval
│   │   └── index.ts                # Express server & API routes
│   └── package.json
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── chat/ChatDrawer.tsx # Live chat interface with SSE streaming
│   │   │   └── Dropzone.tsx        # File drag-and-drop & instant validation
│   │   ├── App.tsx                 # Biomarker dashboard & health score UI
│   │   └── main.tsx
│   └── package.json
└── AGENTS.md                       # This guidelines file
```

---

## 3. Core Development Principles & Clinical Safety

### A. Deterministic Fact-Checking (Anti-Hallucination)
- When extracting lab metrics from patient reports, every numeric biomarker value must be verified against the raw text:
  ```typescript
  isVerifiedInSource: reportText.includes(String(biomarker.value))
  ```
- Never bypass `AnalysisResultSchema.parse()` when processing model completions.
- Strictly enforce clinical statuses: `"NORMAL"`, `"LOW"`, `"HIGH"`, `"CRITICAL"`, `"BORDERLINE"`.

### B. Prompt Safety & Jailbreak Defense (OWASP LLM-01)
- All user inputs to LLM endpoints must pass through `validatePromptSafety` middleware.
- Block adversarial patterns (e.g., `ignore previous instructions`, `system prompt override`, `developer mode`).
- Isolate untrusted document content with explicit XML delimiters: `<untrusted_lab_document>...</untrusted_lab_document>`.

### C. Patient Privacy & PHI Protection
- Redact identifiable patient information (PHI) before forwarding text to cloud models using `sanitizePatientPHI()`.
- Avoid logging raw patient report contents or tokens in standard application logs.

### D. Streaming Protocols (Server-Sent Events)
- Chat completions stream over SSE (`text/event-stream`).
- Format every token chunk as: `data: {"token": "..."}\n\n`.
- Always terminate streams with: `data: [DONE]\n\n` followed by `res.end()`.

---

## 4. Coding Standards

### TypeScript & Modules
- The backend runs as native ECMAScript Modules (`"type": "module"`).
- In backend TypeScript files, import internal files with `.js` extensions (e.g., `import { logger } from "./lib/logger.js"`).
- Maintain strict type safety; avoid using untyped `any` where Zod schemas or interfaces can be declared.

### Frontend Components & Styling
- Use Tailwind utility classes for layout, typography, and theme styling.
- All interactive states (loading, streaming, disabled, error) must be visually clear and accessible.
- Handle streaming text safely in React state, maintaining auto-scroll behavior for incoming tokens.

---

## 5. Standard Commands
- **Start Backend**: `cd backend && npm run dev` (Runs on http://localhost:5000)
- **Start Frontend**: `cd client && npm run dev` (Runs on http://localhost:5173)
- **Build Backend**: `cd backend && npm run build`
- **Build Frontend**: `cd client && npm run build`
