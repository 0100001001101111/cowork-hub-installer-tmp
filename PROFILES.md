# Hub Edition Presets & Budget Optimization Guide

Use this guide when choosing the preset and AI stack in Phase 0 of [CLI_INSTALLER_PROMPT.md](./CLI_INSTALLER_PROMPT.md) or [COWORK_HERMES_INSTALLER_PROMPT.md](./COWORK_HERMES_INSTALLER_PROMPT.md).

---

## Preset A: `Personal` (ADHD-Friendly Life Hub)

Best for everyday personal organization, shopping, travel, ideas, voice brain-dumps, and low-friction capture.

| Setting | Default |
|---|---|
| **Tone** | Warm, calm, encouraging, concise (1–3 short lines, zero clutter) |
| **Core folders** | `Clothes`, `Skincare`, `Hair`, `Travel`, `Ideas`, `Tasks` |
| **Staging drawer** | `Random` (always listed last; auto-graduates at **3** saves sharing a theme like `Home Decor`, `Recipes`, `Gifts`, `Fitness`, `Books`, `Pets`) |
| **Profile memory examples** | Preferred name, clothing/shoe sizes, skin/hair type, favorite brands, home airport, dietary notes |
| **Active watchers** | Retail price-drop watcher (% drop or target $) + Flight price watcher |
| **Digest schedule** | Nightly at `20:00` (`DIGEST_MODULES=todos`; optional `recent_items`, `active_trackers`, `timetree`) |
| **Calendar shell** | `TimeTree` (disabled by default; ready when token + calendar ID added) |
| **Web screenshots sync** | `SYNC_MEDIA=true` (screenshots visible in private Vercel Command Station) |
| **Gemini Notebook feed** | Enabled via secret `/feed/<token>` URL (`All Saved Items`, `By Category`, `To-Dos`, `Trackers`, `Reminders`) |

---

## Preset B: `Work` (Executive / Project / Knowledge Hub)

Best for day-to-day work tasks, founders, consultants, operators, engineers, or managers juggling clients, meetings, spreadsheets, research links, voice follow-ups, and action items.

| Setting | Default |
|---|---|
| **Tone** | Crisp, sharp, executive, concise (action-oriented, zero fluff) |
| **Core folders** | `Clients`, `Projects`, `Meetings`, `Docs`, `Research`, `Action Items` |
| **Staging drawer** | `Inbox` (always listed last; auto-graduates at **3** saves sharing a theme like `Hiring`, `Vendors`, `Legal`, `Competitors`, `Product`, `Sales`) |
| **Profile memory examples** | Preferred name, role/title, company, active top-3 quarterly priorities, key teammates/clients, working hours |
| **Voice note behavior** | Splits post-meeting voice brain dumps into structured `Meetings` notes + `Action Items` to-dos + dated follow-up `Reminders` |
| **Active watchers** | Optional URL/competitor/pricing change monitor (off unless requested) |
| **Digest schedule** | Morning brief (`08:00`: open Action Items + today's reminders + optional calendar) and/or EOD wrap (`17:30`: completed vs. open tasks + today's saves) |
| **Calendar shell** | `Google Calendar` or `TimeTree` (disabled by default until credentials added) |
| **Web screenshots sync** | **`SYNC_MEDIA=false` recommended by default** for sensitive work screenshots (keeps screenshots strictly on the local host unless explicitly opted in) |
| **Gemini Notebook feed** | Optional — warn clearly if work involves NDA/client-confidential material before enabling a cloud-hosted `/feed/<token>` URL; for strict confidentiality, prefer **Local-only** or **Cloudflare Access** |

---

## Preset C: `Hybrid / Custom`

Start from `Personal` or `Work`, then override:
- Custom core folder list (keep to 5–7 core folders max to prevent visual overload)
- Custom staging drawer name (`Random` or `Inbox`) and graduation threshold (`2`–`5`, default `3`)
- Custom digest time(s) and enabled modules
- Custom privacy posture (`Vercel + GitHub`, `Cloudflare Access`, or `Local-only`)

---

## How to Stretch a $20/mo Google AI Pro Plan (Free AI + Local Models)

### How far does the $20/mo Google AI Pro (`agy`) plan actually go?
- Quota refreshes **every 5 hours** (plus a rolling weekly cap) inside a **shared quota pool** weighted by model cost.
- For **normal day-to-day Telegram capture, reminders, quick email drafts, and meeting recaps**, $20/mo is usually plenty **if** routine tasks do not burn heavy thinking models.
- What burns the 5-hour cap fast: sending every link save, digest, and folder tag to a high-reasoning model, or pasting huge raw spreadsheets/PDFs into chat instead of parsing them with Python first.

### The 4-Layer Work Optimization Stack ($20/mo total, $0 extra)

1. **Layer 1 — Zero-Token Deterministic Fast Paths ($0, 0 quota):**
   - Handle `done <id>`, `todos`, `undo`, `dashboard link`, duplicate URL checks, and digest formatting directly in Python/SQLite with **zero** LLM calls.
   - In Cowork (`~/Cowork/`), always parse CSVs/Excel/PDFs with local Python (`openpyxl`, `pypdf`, `pdfplumber`) first and pass only extracted summaries or relevant rows to the model.

2. **Layer 2 — Tiered Gemini Usage Inside the $20 Plan (saves 60–80% quota):**
   - **Fast tier** (Gemini Flash or `--effort low`): Link metadata, `Inbox` theme tagging, simple saves, short reminder parsing, routine rewrites.
   - **Deep tier** (Gemini Pro / Neon `medium`–`high`): Multi-item post-meeting voice dumps, complex email/proposal drafting, screenshot analysis, and hard work synthesis.
   - **NotebookLM bonus (included in $20 Pro):** Point NotebookLM at the hub's `/feed/<token>` URL so heavy Q&A across weeks of work notes happens in NotebookLM instead of burning `agy` CLI quota.

3. **Layer 3 — Free Cloud AI Overflow ($0/mo, no credit card required):**
   Wire these as automatic **quota-only overflow** (or dedicated non-NDA background workers) so hitting a 5-hour Gemini cap never stalls her workday:

| Free Provider | Cost / Card | Typical Free Limits | Best Role | Privacy / NDA Rule |
|---|---|---|---|---|
| **Groq Cloud API** (`GROQ_API_KEY`) | **$0**, no card | ~10–30 RPM, ~100–1,000 RPD, ~200k tokens/day (`qwen/qwen3.8-27b`, `openai/gpt-oss-120b`/`20b`, plus fast `whisper-large-v3-turbo`) | **Best #1 free overflow** for quick work chat, JSON tagging, short drafts, and audio transcription | Not trained on by default; still avoid ultra-strict NDA docs if client forbids cloud APIs |
| **Google AI Studio Free Tier** (`GEMINI_API_KEY`) | **$0**, no card | Permanent daily free Flash / Flash-Lite / Gemma quota (resets midnight PT) | **Best background helper** for non-confidential link summaries, `Inbox` clustering, and overflow | **NO NDA / CLIENT SECRETS** — Google's free API tier may use inputs to improve products (outside EEA/UK/CH) |
| **OpenRouter Free Tier** (`OPENROUTER_API_KEY`) | **$0**, no card (or $10 one-time unlocks 1,000/day) | 50 req/day on `:free` models (20 RPM); 1,000 req/day after $10 lifetime credit | Optional 3rd backup when both Gemini and Groq hit limits | Varies by upstream host — treat as non-confidential unless host policy is verified |
| **ChatGPT Free** (browser) | **$0** | Rolling free web turns | Ad-hoc manual second opinion in browser | Manual only |

4. **Layer 4 — Free Local Models ($0/mo, 100% private & offline for NDA files):**
   Local models never hit rate limits and never leave the MacBook, making them ideal for confidential work files — **as long as RAM limits are respected**:

| Machine RAM | Voice Transcription (`mlx-whisper` / `faster-whisper`) | Local LLM (Ollama or Apple MLX) | Recommended Setup |
|---|---|---|---|
| **8 GB RAM** | **Yes** (~300 MB RAM only during transcription, ~1s) | **Skip** (swaps disk and slows Chrome/Zoom/Slack) | $20 Gemini Pro + `mlx-whisper` + Groq/AI Studio free overflow |
| **16 GB RAM** (most work MacBooks) | **Yes** (always recommended) | **On-demand only with auto-unload** (`OLLAMA_KEEP_ALIVE=2m`) | Install **`gemma3:4b`** (~3 GB RAM, fast tagging/rewrites) or **`qwen3.5:9b`** 4-bit (~5.5 GB RAM, strong tool/doc helper). Use ONLY for NDA/offline files, background sorting, or 5-hour quota cooldowns — never keep loaded 24/7. |
| **24 GB+ RAM** | **Yes** | **Yes (comfortable)** | `qwen3.5:9b` (or 12B–14B 4-bit via MLX/Ollama) handles all background `Inbox` sorting and private NDA doc work cleanly with zero laptop lag. |

---

## Budget & Host Comparison (<= $20/month)

| Setup | Est. Monthly Cost | 24/7 When Laptop Closed? | Voice Notes + Vision | Best For |
|---|---:|---|---|---|
| **Google AI Pro (`agy` CLI) + Groq Free + local `mlx-whisper` (+ optional auto-unloading local model)** on Mac | **$20/mo** | Only when Mac is awake | Native + offline Whisper | **Best overall $20/mo work setup** — includes Gemini Pro, NotebookLM Pro, free overflow, and optional private local NDA helper |
| **$5 Linux VPS + Paid Gemini API (+ Groq Free overflow)** | **~$8–$12/mo** | **Yes (true 24/7)** | Native (fast 1–2s) | **Best for MacBook users** who want reliable work reminders away from their desk and zero laptop RAM drain |
| **ChatGPT Plus (`codex` CLI) + Groq Free + local `mlx-whisper`** on Mac | **$20/mo** | Only when Mac is awake | `codex` (text + screenshots) + local `mlx-whisper` (voice) | Mac users who already pay for ChatGPT Plus and want zero extra spend |

### Non-Negotiable Quality & MacBook Guardrails
- **Never silently downgrade user-facing replies:** Keep the primary frontier model in charge of main work replies, meeting synthesis, and screenshot reads. When quota overflow or a local model handles a turn, log it and tag/mention it clearly.
- **Auto-unload local models on 16 GB laptops:** Always set `OLLAMA_KEEP_ALIVE=2m` (or unload MLX after the task) so RAM returns immediately to Chrome, Zoom, and Slack.
- **MacBook sleep note:** If hosted on a laptop instead of a Mac Mini or $5 VPS, Telegram queues messages safely while asleep, but reminders and replies pause until the lid opens.
