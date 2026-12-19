# abdelrahmansheta.com — Production Bilingual Voice & Chat AI System

**Live System:** [https://abdelrahmansheta.com](https://abdelrahmansheta.com) | **Full Architecture:** [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) | **Build & Incident Log:** [`docs/PROGRESS.md`](./docs/PROGRESS.md)

Production bilingual (English + Egyptian/Gulf Arabic code-switching) voice and chat portfolio engineered with deterministic pre-output guardrails, automated Promptfoo evaluation suites, atomic serverless spend ceilings, and verified cross-model HTTP 402 failover.

---

## System Architecture

```mermaid
flowchart LR
    U["User (EN / Masri AR Voice or Text)"] --> B["BotID Protection"]
    B --> API["Next.js 16 Single-Brain API (app/api/_lib/brain.ts)"]
    API --> CAP["Supabase Atomic DB Voice Spend Cap ($27/$30)"]
    API --> STT["ElevenLabs Scribe v2 (13.1% WER Code-Switch)"]
    API --> LLM["Primary: DeepSeek V4 Flash (Alibaba Singapore)"]
    LLM -- "HTTP 402 Failover" --> FB["Fallback: Qwen"]
    LLM --> G["Deterministic Guard (lib/brain/guard.ts)"]
    FB --> G
    G --> OUT["Validated Structured Response (Zod 4)"]
```

---

## Key Engineering Decisions & Verified Benchmarks

### 1. Deterministic Bilingual Guardrails (`lib/brain/guard.ts`)

Pure-function, zero-LLM red-line guard enforced on every turn and build-time corpus check:

- Normalizes Arabic-Indic digits (`٠١٠٥٥٥٠١٤٣`), strips tatweel/tashkeel, and unifies Arabic character variants before validation.
- Runs `libphonenumber-js`, canary-token detection, and cross-sentence `digitCarry` checks so obfuscated contact/PII leaks cannot bypass filters.
- Verified across **`416+` Vitest unit tests** (`tests/guardrails/01-contact.test.ts` through `05-voice-caps.test.ts`).

### 2. Empirical STT Selection for Arabic/English Code-Switching (arXiv `2605.19069`)

| Provider                 | Code-Switch WER (e.g., `"عملت deploy للـ backend"`) | Selected |
| :----------------------- | :-------------------------------------------------: | :------: |
| **ElevenLabs Scribe v2** |                      **13.1%**                      | **Yes**  |
| OpenAI                   |                        41.0%                        |    No    |
| Azure                    |                        55.0%                        |    No    |
| Google                   |                        60.0%                        |    No    |

### 3. Cost Governance & Live Failover

- **Atomic DB Spend Cap:** Enforces a `$27/$30` voice spend ceiling via atomic DB row updates to prevent serverless cold-start double-spend.
- **Regional Sovereignty & Failover:** Runs `DeepSeek V4 Flash` via Alibaba Singapore (keeping speech processing out of PRC), documented catching Alibaba's `prompt_tokens_details.cached_tokens` pricing omission, and verified live HTTP 402 failover to `Qwen`.

### 4. Automated LLM Evaluation (`scripts/eval/promptfooconfig.yaml`)

5 Promptfoo eval suites — `dialect`, `factuality`, `language-switch`, `redline`, and `tools` — benchmarking DeepSeek vs. Claude Haiku using a Sonnet 5 rubric judge.

---

## Stack

Next.js 16 · React 19 · TypeScript · Vercel AI SDK 7 · Zod 4 · ElevenLabs · Supabase · Resend · Vitest · Promptfoo · BotID
