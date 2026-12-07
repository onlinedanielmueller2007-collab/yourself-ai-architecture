# Architecture Overview (EU Data Residency)

YOURSELF isolates edge web delivery, AI inference orchestration, and neural voice synthesis across verifiable European endpoints.

```mermaid
flowchart LR
  User["Browser Client (/app)"] --> Edge["Cloudflare Workers Edge (yourself-hypnosis.com)"]
  Edge -->|"GENERATION_EDGE_RATE_LIMITER"| Bridge["Cloud Run Bridge (yourself-studio-eu, europe-west3)"]
  Bridge -->|"Keyless OAuth2 (Metadata SA)"| Vertex["Google Cloud Vertex AI (europe-west3 / gemini-3.5-flash)"]
  Edge -->|"Restricted GCP API Key"| TTS["Google Cloud Text-to-Speech (eu-texttospeech.googleapis.com / Chirp 3 HD)"]
```

## Components

1. **Web Application & Edge Gateway (`Cloudflare Workers`, `Next.js` + `@opennextjs/cloudflare`):**
   - Serves localized landing routes (`/`, `/en`), legal disclosures (`/impressum`, `/datenschutz`), and the interactive live coaching studio (`/app`).
   - Enforces edge rate limiting via `GENERATION_EDGE_RATE_LIMITER` (`5 requests / 60s` per client IP) on live AI and TTS routes (`/api/studio/reflect`, `/api/studio/session`).
   - Enforces strict Content-Security-Policy headers (`media-src 'self' blob:`) so synthesized MP3 audio streams exclusively via ephemeral browser `Blob` object URLs.
2. **Compute & Keyless GCP Auth (`Cloud Run`, `europe-west3` Frankfurt):**
   - `yourself-studio-eu` runs under dedicated least-privilege service account `yourself-studio-eu` (`roles/aiplatform.user`, `roles/serviceusage.serviceUsageConsumer`).
   - Authenticates to Vertex AI exclusively via short-lived OAuth2 tokens from the Cloud Run metadata server without static service-account JSON keys.
3. **LLM Inference (`Google Cloud Vertex AI`, `europe-west3` Frankfurt):**
   - Uses `gemini-3.5-flash` with deterministic structured JSON schemas (`responseMimeType: "application/json"`, `thinkingBudget: 0`) for check-in reflection and 3-phase script generation.
   - Enforces non-medical boundaries and crisis detection in system instructions before generating any audio script.
4. **Neural Audio Synthesis (`Google Cloud Text-to-Speech EU`):**
   - Calls `https://eu-texttospeech.googleapis.com/v1/text:synthesize` with `Chirp 3 HD` voices (`en-US-Chirp3-HD-Aoede`, `en-US-Chirp3-HD-Charon`, `de-DE-Chirp3-HD-Aoede`, `de-DE-Chirp3-HD-Charon`) producing MP3 audio returned to the live studio player.
