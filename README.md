# Padhke Sunao

Voice-first explainer prototype (React + Vite) helping citizens review loan and land mutation forms clause by clause in **Hindi, Telugu, Marathi, or Bengali** before signing or thumbprinting, and handing an English consent summary to the officer.

## How to Demo (For Judges)

You can experience the complete end-to-end citizen-to-officer flow in **under a minute** using the built-in guided demo — **no API keys or setup needed**:

1. **Open the app** (via the live link or `http://localhost:8080`).
2. **Tap the Settings (`⚙`) icon** in the top-right corner of the navigation bar.
3. **Click the `Demo mode` button.**
4. **Watch the full walkthrough unfold automatically:**
   - **Form Walkthrough:** The guide reads the **Farm Equipment Loan** form clause by clause in Hindi using pre-rendered Sarvam Bulbul audio while updating the 5-stone progress trail.
   - **Citizen Doubt & Answer:** On Clause 3 (the risky 18% penalty clause), the demo simulates the citizen asking a voice question (*"देर से किस्त देने पर कितना जुर्माना लगेगा?"*), retrieves the grounded answer from the form, reads it aloud, and marks that clause **Amber** (needs clarification).
   - **Summary & Officer Handoff:** After completing all 5 clauses, it reads the final citizen consent summary and automatically opens the plain, high-contrast **Officer View** showing every Green/Amber/Red decision and recorded doubt in English.
5. Tap **Stop** at any time to return to interactive mode and try selecting any of the 4 languages (`हिंदी`, `తెలుగు`, `मराठी`, `বাংলা`), testing voice commands/questions, or tapping **Switch to Officer View** manually.

## Two Operating Modes

### 1. No-Key Mode (Default / Zero-Key Startup)
Starts with **no `.env` file and no API keys**:

```bash
docker compose up --build
```

Then open **`http://localhost:8080`** (or run `npm install && npm run dev` locally).

- **What works with no key:** Language selection (`हिंदी`, `తెలుగు`, `मराठी`, `বাংলা`), all **344 bundled Sarvam Bulbul Opus audio clips** (prompts, sections, summaries, answer cards, readback frames, error notices, and cues), built-in Tractor Loan and Land Mutation forms, voice/button check-ins, intent handling, browser `SpeechRecognition` mic fallback, Demo mode, and Officer View.
- **What shows a clear illustrated notice with no key:** Live features that require Sarvam AI — **Camera scan / Scan new form** (Document AI + `sarvam-105b`), **live Sarvam STT** (`VITE_USE_SARVAM_STT=true`), and **dynamic Bulbul TTS** for newly scanned documents — display a large illustrated notice in the citizen's chosen language (`err.key_not_set`, `err.key_invalid`, `err.quota_exceeded`, or `err.bridge_unreachable`) and play its pre-rendered clip. Browser `speechSynthesis` / `getVoices()` is **never** used anywhere in the app.

### 2. Full Mode (With `SARVAM_API_KEY`)
Create `.env` from `.env.example` and set `SARVAM_API_KEY`:

```bash
cp .env.example .env
# Edit .env and set SARVAM_API_KEY=your_key
docker compose up --build
```

- `web` (Nginx on `http://localhost:8080`) serves the built React app and proxies `/api/sarvam/` to the internal `bridge` service (`client_max_body_size 15m`, `proxy_read_timeout 180s`).
- `bridge` (Python, internal only — no published host port) keeps `SARVAM_API_KEY` strictly on the server side (never in the frontend bundle, browser, or web image) and powers Document AI OCR (`/ocr`, `/scan`), `sarvam-105b` section summaries (`/summarize`, `/qa`), `saaras:v4` codemix STT (`/stt`), and prioritized `bulbul:v4-flash` TTS (`/tts`, `/session/{id}/audio/enqueue`).

For local development outside Docker:

```bash
# Terminal 1 — Python Sarvam bridge
.venv/bin/python scripts/sarvam_server.py

# Terminal 2 — Vite dev server (proxies /api/sarvam -> 127.0.0.1:8787)
npm run dev
```

## Bundled Audio & Verification (`hi`, `te`, `mr`, `bn`)

Spoken lines live in [content/strings.json](content/strings.json) in Devanagari (Hindi/Marathi), Telugu script, and Bengali script. Pre-rendered Opus clips live in `public/audio/<lang>/<id>.opus` alongside [public/audio/manifest.json](public/audio/manifest.json) and are generated with **Sarvam Bulbul (`bulbul:v4-flash`)**:

- `hi`: `ritu_hi_banking`
- `te`: `kavitha_te_conversation`
- `mr`: `ishita_mr_conversational`
- `bn`: `roopa_bn_conversational`

Every `npm run build` runs `python3 scripts/verify_audio.py` before `tsc --noEmit && vite build` and fails if any clip is missing, empty, or unequal across languages (requires no API keys).

```bash
# Verify completeness across hi, te, mr, bn (zero keys required)
python3 scripts/verify_audio.py

# Regenerate only new/changed clips using Sarvam Bulbul
.venv/bin/python scripts/generate_audio.py --engine sarvam
```

## Testing

```bash
.venv/bin/python -m unittest -v scripts/test_sarvam_tools.py
npm test && npm run build
```
