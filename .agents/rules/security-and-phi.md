# Security, Prompt Defense & PHI Privacy Rules

## 1. Prompt Injection & Jailbreak Defense (OWASP LLM-01)
- All user-facing LLM endpoints MUST pass through `validatePromptSafety` (`backend/src/middleware/promptGuard.ts`).
- Block adversarial override patterns (e.g., `ignore previous instructions`, `system prompt override`, `developer mode`, secret/prompt exfiltration).
- Wrap all untrusted lab document text sent to models inside explicit XML delimiters:
  ```xml
  <untrusted_lab_document>
  ...raw report text...
  </untrusted_lab_document>
  ```

## 2. Patient Privacy & PHI Hygiene
- Always sanitize identifiable patient data via `sanitizePatientPHI()` (`backend/src/lib/sanitizer.ts`) before forwarding text to cloud AI providers.
- Never log raw patient report contents, PHI, Supabase JWT tokens, or API keys in console output or Pino log files (`backend/logs/app.log`, `backend/logs/error.log`).

## 3. API, Auth & File Upload Hardening
- Protect all sensitive routes with `requireAuth` (`backend/src/middleware/auth.ts`) and bind database queries to the authenticated user token.
- Validate all uploaded PDF and image files with magic-byte and MIME checks (`backend/src/middleware/fileValidator.ts`).
- Preserve `helmet`, CORS configuration, and `rateLimiter` middleware on the Express server.
- Never commit `.env` files, `GROQ_API_KEY`, or Supabase service role keys.
