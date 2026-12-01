# Clinical Safety & Anti-Hallucination Rules

## 1. Deterministic Source Verification
- Every numeric biomarker extracted by an LLM from a patient lab report MUST be verified verbatim against the raw OCR/PDF source text:
  ```typescript
  isVerifiedInSource: b.value !== null && b.value !== undefined
      ? reportText.includes(String(b.value))
      : true
  ```
- Never remove, bypass, or hardcode `isVerifiedInSource` to `true` when numeric values are extracted.

## 2. Strict Zod Schema Validation
- Always parse and validate AI extraction outputs using `AnalysisResultSchema.parse()` from `backend/src/ai/biomarkerSchema.ts`.
- Strictly enforce clinical status enums: `"NORMAL"`, `"LOW"`, `"HIGH"`, `"CRITICAL"`, `"BORDERLINE"`.
- Never return unvalidated or raw LLM JSON directly to the frontend or database.

## 3. Extraction Temperature & RAG Grounding
- Keep LLM temperature low (`<= 0.1`) for structured lab report extraction to maximize factual consistency.
- In RAG chat (`POST /api/chat/stream`), ground answers strictly in the retrieved top chunks from the patient's lab report.
- Always preserve the refusal policy: if a test, disease, or value is not present in the retrieved context, refuse to speculate and direct the user to consult their physician.
- Always include an educational disclaimer stating that AI insights do not substitute professional medical advice.
