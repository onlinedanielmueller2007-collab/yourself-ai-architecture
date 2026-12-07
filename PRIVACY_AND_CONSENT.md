# Privacy, Consent & Provenance-Aware Memory

YOURSELF is designed around strict user agency, data minimization, and GDPR alignment.

## 1. Separation of Epistemic Layers (Provenance Model)

Every reflection cycle keeps three layers strictly separated:

| Layer | Description | Promoted Automatically? |
| :--- | :--- | :--- |
| `raw_checkin` | The user's own words from the structured check-in. | Stored only with `C-MEMORY` |
| `ai_hypothesis` | Pattern reflection suggested by Vertex AI (`gemini-3.5-flash`). | Never treated as fact |
| `user_confirmed_pattern` | Edited or explicitly confirmed phrasing approved by the user. | Only upon explicit user action |

## 2. Versioned, Revocable Consent Scopes

Users control three independent consent scopes inside the `/app` studio:

- **`C-AI-SESSION`:** Permits sending check-in text to Google Cloud Vertex AI (`europe-west3` Frankfurt) for reflection and script composition.
- **`C-AUDIO`:** Permits synthesizing the confirmed script into MP3 audio via Google Cloud EU Text-to-Speech.
- **`C-MEMORY`:** Permits storing workspace sessions locally (`yourself.studio.library.v1`). Disabling or revoking prevents persistence without blocking stateless single-session testing.

## 3. Instant Export & Deletion Cascade

Inside `/app` (`Memory & Privacy`), users can export their entire structured workspace state as JSON or execute an instant deletion cascade that clears stored check-ins, AI hypotheses, confirmed patterns, and audio scripts immediately.

## 4. Non-Medical Safety Boundary

YOURSELF is self-development and coaching software. Prompt instructions enforce non-diagnostic framing and detect acute distress signals (`crisisBoundary: true`) to halt hypnosis script generation and surface crisis support resources instead.
