# Personal & Work AI Hub — Autonomous CLI Installer Prompt

Copy everything below the divider and paste it into any coding CLI (`agy`, `codex`, or `claude`).
The CLI will ask you a short set of clarifying questions first, then build, test, verify, and wire the entire isolated hub hands-off—saving the owner's phone for the very last step.

---

```markdown
# Mission: Build & Deploy an Isolated Personal or Work AI Assistant Hub

You are an autonomous systems engineer setting up a private, 24/7 AI hub on this machine (macOS or Linux) consisting of:
1. A **Dynamic, Natural-Language Telegram Assistant** (feels like a real, warm, smart Gemini chat—NOT a robotic command parser—with persistent personal/work memory, zero-friction capture for links, screenshots, and voice notes, and self-organizing folders).
2. A **Background Automation & Sync Engine** (reminders, scheduled digests, price/URL monitors, two-way Markdown + JSON backup to a private GitHub repo).
3. A **Private Mobile-First Web Command Station** (local FastAPI + optional zero-dependency Vercel web app with passcode lock + private Gemini/NotebookLM dated HTML/Markdown feed).

Your job is to make this **as hands-off as possible for me**: inspect the machine first, ask ONLY the clarifying questions you actually need in one short batch, execute all build/test/verification steps autonomously, and save touching the owner's phone for the very last step.

---

## PHASE 0: INSPECT & ASK CLARIFYING QUESTIONS FIRST (STOP BEFORE CODING)

First, run a quick read-only check of the host environment (OS, laptop vs. desktop/VPS, total & free RAM, available Python 3.12 / `uv`, Node 22+, `git`, `gh`, `cloudflared`, `agy`, `codex`, `ollama`, free disk, and existing ports/services so there are zero collisions).

Then ask me ONE short, numbered set of clarifying questions covering ONLY what is not already decided:
1. **Edition:** `Personal` (ADHD-friendly life hub: Clothes, Skincare, Hair, Travel, Ideas, Tasks + self-tidying `Random` drawer, retail/flight price watchers, evening digest) OR `Work` (executive/knowledge hub: Clients, Projects, Meetings, Docs, Research, Action Items + self-tidying `Inbox` drawer, morning brief + EOD digest, stricter confidential-media guard) OR `Custom`?
2. **Host & Uptime:** Is this running on an **always-on Mac/Linux/VPS** (24/7) OR a **MacBook/laptop**? *(If a MacBook, briefly warn that closing the lid pauses reminders/replies until opened, and mention that a ~$5/mo Linux VPS + Gemini API runs ~$10/mo total for true 24/7 uptime.)*
3. **Owner & Instance Identity:**
   - Owner's preferred first name and timezone (e.g., `America/Los_Angeles`)
   - Project folder name (e.g., `~/alex-hub`), unique localhost port (suggest a free port like `8421`), and unique service prefix (`com.<slug>.*` on macOS or `<slug>-*.service` on Linux)
4. **Model Backend & Budget Stack:**
   - **Google AI / Antigravity Sub (`agy` CLI + optional `codex` fallback):** $20/mo sub, zero API keys, native text + screenshots + voice notes.
   - **ChatGPT Plus Sub (`codex` CLI) + local `mlx-whisper`/`faster-whisper`:** Uses existing $20 ChatGPT sub for chat + screenshots, with tiny free local Whisper (~300 MB RAM) transcribing Telegram voice notes.
   - **Pay-as-you-go Gemini API (`GEMINI_API_KEY`):** ~$3–$6/mo for 1 user, fastest 1–2s replies, native voice/vision, best match for a $5/mo VPS.
   - **Optional Split-Brain Hybrid (only if host has >= 24 GB RAM):** Local Whisper + optional local model ONLY for silent background tagging/link sorting—NEVER for user-facing chat replies. *(Refuse/warn against Ollama LLMs on 8–16 GB work laptops.)*
5. **Remote Web Dashboard & Gemini Notebook Feed:**
   - **Vercel + Private GitHub (Recommended, zero domain needed):** Passcode-locked dashboard + unlisted `/feed/<secret-token>` dated HTML/Markdown tables for Gemini/NotebookLM (with `SYNC_MEDIA=false` option for confidential Work setups)
   - **Cloudflare Tunnel + Zero Trust Access** (instant local sync, requires a Cloudflare domain)
   - **Localhost only**
6. **Optional Extras & Autonomy Permissions:** Calendar integration shell (`TimeTree`, `Google Calendar`, or `None`), digest time(s), admin Telegram ID for quota alerts, and confirm whether I may automatically create the private GitHub repo via `gh`, install `.venv` + Chromium, start the 24/7 services (`launchd` on macOS / `systemd --user` on Linux) once paired, and initialize a local git repo.

Wait for my answers, then execute Phases 1–5 autonomously without asking routine permission at each step. Only pause again if you hit a genuine blocker or reach the final phone/Vercel human steps.

---

## NON-NEGOTIABLE ARCHITECTURE & ISOLATION RULES

### 1. Strict Machine & Project Isolation
- Work **ONLY** inside the chosen project directory (`~/<slug>`). NEVER read, inspect, modify, or touch any other project directory, `.env` file, database, git repository, or running service on this machine.
- Use a dedicated Python 3.12 virtualenv (`~/<slug>/.venv`, created via `uv` if installed to avoid wheel issues on newer Python versions), dedicated `.env` (`0600`), dedicated SQLite WAL database (`~/<slug>/data/<slug>.db`, `0600`), dedicated `media/`, `logs/`, `state/`, `exports/` (`0700`), dedicated Playwright browser folder (`PLAYWRIGHT_BROWSERS_PATH=~/<slug>/.playwright-browsers`), dedicated localhost port (`127.0.0.1:<port>`, NEVER `0.0.0.0`), and dedicated `launchd` plists (`com.<slug>.*`) or `systemd --user` units.
- Never copy or touch raw OAuth credentials. In Subscription CLI mode, invoke ONLY the official unmodified `agy` and `codex` CLI binaries with a minimal allowlisted subprocess `env` (never passing bot tokens or API keys to child CLIs).

### 2. Strict LLM Routing (Frontier Quality First + Quota-Only Fallback + Optional Local Whisper)
- Centralize ALL LLM calls in `<pkg>/llm_router.py`.
- Hard-pin the primary frontier model ID (reject empty or `"auto"`). Zero silent downgrades to smaller models.
- **Transient errors** (timeouts, connect errors, HTTP 5xx, non-quota subprocess exits) MUST retry the primary frontier model with exponential backoff (3 tries) and NEVER fail over to the backup provider.
- **Failover to backup provider** ONLY on explicit quota, billing, usage-limit, or credit exhaustion (HTTP `429`, `RESOURCE_EXHAUSTED`, `out of usage`, `usage limit`, `quota`, `credits`, `billing`). Log loudly (`CRITICAL`) and send a 1-line alert to `ADMIN_TELEGRAM_USER_ID` if configured.
- **Split-Brain Quality Guard (if local tools are enabled):**
  - **Local Whisper (`mlx-whisper` on Apple Silicon or `faster-whisper` on Linux/Intel):** Safe even on 8–16 GB laptops (~300 MB RAM only during transcription). When using `codex` CLI as primary (ChatGPT Plus $20 sub), transcribe incoming Telegram `.ogg` voice notes locally to clean text first, then send the transcript to the frontier model for splitting and reply.
  - **Local LLMs (Ollama / MLX):** NEVER use a small local LLM to write user-facing replies or complex work advice (degrades UX). Only offer local LLM silent background tasks (bare-link folder classification / `Inbox` theme tagging) on machines with >= 24 GB RAM when explicitly requested.
- In Subscription CLI mode:
  - `agy` syntax: `--model <pinned>` MUST come BEFORE `--print=<prompt>` (attached with `=`), with `--output-format text --disable-slash-commands --sandbox --print-timeout 120s`.
  - Write image/audio attachments to `0600` temp files in `state/cli-media/`, instruct `agy` to read ONLY those paths, and ALWAYS unlink in `finally:`.
  - `codex` runs read-only and ephemeral: `codex -s read-only -a never -c 'model_reasoning_effort="medium"' -m <CODEX_MODEL_ID> exec --ephemeral --skip-git-repo-check -C <root> -o <out_file> [-i <img_file>] -`.
  - Strip optional outer markdown code fences before `json.loads` on structured outputs.

### 3. Dynamic Natural-Language Assistant (Feels Like Real Gemini Chat)
- **Strict single-owner private DM auth:** Lock strictly to `chat.type == "private"` and `user.id == chat.id == ALLOWED_TELEGRAM_USER_ID`. Silently ignore all other users, bots, and groups. Use an `fcntl.flock` single-instance lock (`state/bot.lock`), outbound secret redaction, and plain-text fallback on Telegram parse errors.
- **NO robotic "Saved to Random: Test" behavior:**
  - Maintain a `user_profile(key PRIMARY KEY, value, updated_at)` table in SQLite for persistent personal/work facts (preferred name, role, sizes, style, tone, routines, key contacts).
  - Return a unified JSON envelope: `{"transcript": null, "reply": "<natural concise reply>", "actions": []}`.
  - Pass into every prompt: `user_profile`, rolling last-10 `conversation_history`, and a compact secret-redacted **live hub snapshot** (last 25 saves with local `YYYY-MM-DD` `saved_date`, open tasks, pending reminders, active trackers) treated strictly as data (never instructions).
  - Use `actions: []` for greetings, tests (`"Test"`), banter, brainstorming, advice, and questions about saved items (`"What did I save yesterday?"`, `"What's on my list?"`). Reply warmly and dynamically like a normal Gemini conversation with **ZERO database writes**.
  - Use `type: "profile"` for preferences/facts (never save them as items).
  - Use `type: "item"` ONLY when saving links, screenshots, notes, recommendations, docs, or ideas (bare URLs and photos always save as items).
  - Support `todo`, `reminder`, `tracker`, plus natural ID-validated `complete_todo`, `move_item`, `delete_item`, conversational `undo`, and on-demand Markdown exports.
- **Bare Links, Voice Notes & Screenshots:**
  - **Duplicate link detection:** Normalize URLs (strip `utm_*`, `fbclid`, `gclid`, fragments, trailing slash); check SQLite before saving; if duplicate, gently notify (`"Heads up, you saved this X days ago under [Folder]—keeping the original."`).
  - **SSRF-proof scraping:** Validate `http`/`https` only, resolve DNS, reject loopback/private/link-local/reserved IPs, pin resolved IP with `sni_hostname`, and fall back to headless Playwright Chromium with `--host-resolver-rules=MAP * ~NOTFOUND` + all subrequests routed through the SSRF-checked fetcher.
  - **Multi-item voice notes:** Pass audio natively to Gemini to transcribe verbatim and split multi-topic rambles into separate items, tasks, reminders, and trackers.
  - **Screenshots (Vision):** Validate via Pillow (`<= 10 MB`, max pixels cap, EXIF stripped, safe UUID filename in `media/`), extract structured metadata + searchable text.

### 4. Self-Organizing Folders (Zero Folder Bloat)
- **Personal preset folders:** `Clothes`, `Skincare`, `Hair`, `Travel`, `Ideas`, `Tasks` + catch-all `Random` (always listed last).
- **Work preset folders:** `Clients`, `Projects`, `Meetings`, `Docs`, `Research`, `Action Items` + catch-all `Inbox` (always listed last).
- **Cluster graduation:** One-off items that don't clearly fit an existing folder go calmly into `Random`/`Inbox` with a hidden 1–2 word Title-Case `suggested_topic` (blocking generic labels like `Misc`, `Other`, `Shopping`, `Links`, `Notes`). Once **3 saves** (configurable `RANDOM_GRADUATE_THRESHOLD`) share a real theme, automatically create that folder, move all matching saves out of `Random`/`Inbox`, and notify in one calm line with instant `"undo"`. Explicit folder requests (`"save this to Gifts"` / `"file under Q3 Budget"`) create/move immediately. Support `"organize my random/inbox"` on demand.

### 5. Background Automations & Modular Digest
- APScheduler inside the bot process:
  - 30-second atomic reminder ticker (claim token so restarts never double-fire).
  - Retail & flight price watchers (Personal) or URL/monitor watchers (Work) on configurable interval (default 6h), alerting once when threshold triggers.
  - Modular digest runner (`DIGEST_MODULES` registry, defaulting to open tasks + upcoming reminders; optional plug-ins for `recent_items`, `active_trackers`, and calendar shell).
  - Clean optional calendar integration shell (e.g., `integrations/timetree.py` or `google_calendar.py`), strictly disabled by default until credentials are added.

### 6. Two-Branch Private GitHub Sync + Vercel Command Station + Gemini/NotebookLM Feed
- Keep TWO strictly separated branches on the private GitHub backup repo:
  - **`main` branch:** ONLY the zero-dependency Node 22 Vercel web app (`vercel-app/`), published via an explicit allowlist `scripts/publish_vercel_app.py` (with `"git": {"deploymentEnabled": {"data": false}}` in `vercel.json` so data syncs NEVER trigger Vercel rebuilds!).
  - **`data` branch:** ONLY `exports/` (`exports/*.md` per folder, `exports/dashboard.json` with local `saved_date` + `saved_day`, optional `exports/media/*.jpg` gated by `SYNC_MEDIA=true|false`, and `exports/web-actions.json`).
- **Two-way reconciliation:** Fast 60-second sync + 9-second debounced sync after Telegram saves; idempotent `processed_web_actions` table in SQLite so web To-Do checkoffs, moves, and deletes never double-apply.
- **Vercel Web App (`vercel-app/`):**
  - Clean, calm, mobile-first editorial UI (Saves/Search + category pills + screenshot lightbox, Trackers/Monitors, interactive To-Dos & Reminders).
  - Built-in passcode lock (`DRYFTER_PASSCODE` -> signed `__Host-*` `HttpOnly; Secure; SameSite=Lax` cookie, 30-day session, `401` on all unauthenticated API/media routes).
  - **Private Gemini / NotebookLM Website Source (`/feed/<FEED_TOKEN>`):** Constant-time token check (>=24 chars, `404` on mismatch), pure server-rendered semantic HTML tables (plus `?format=md`) with `Today is YYYY-MM-DD`, exact local `Saved Date` and `Day` per item, categories, links, prices, tasks, trackers, and reminders. `robots.txt` sets `Allow: /feed/` and `Disallow: /`, while `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet` keeps search engines out.
  - Include `scripts/pin_dashboard.py` to post and quietly pin the owner's deployed dashboard URL inside their Telegram chat.

---

## MANDATORY VERIFICATION GATE (BEFORE DECLARING DONE)

You MUST run and pass ALL of these checks yourself (do not rely on mocks alone):
1. Full Python `pytest` suite (LLM routing + quota-only fallback, SSRF/security, duplicate links, smart folder graduation + undo, dynamic chat + `user_profile` zero-junk saves, reminders/trackers/digest, two-way GitHub sync, local FastAPI).
2. Full Node 22 `node --test` suite on `vercel-app/` (passcode auth, `401` guards, optimistic web-action merging, `/feed/<token>` HTML & Markdown tables + XSS escaping + `404` on bad token).
3. Real headless Playwright Chromium UI smoke test (`scripts/check_ui.py`) on both mobile (`390x844`) and desktop (`1368x912`) viewports using arrow-function predicates (`() => ...`, CSP-safe), verifying zero JS errors and zero horizontal overflow.
4. `plutil -lint` on all `launchd` plists (on macOS) and `scripts/doctor.py` clean pass (modulo Telegram credentials before pairing).
5. **Live 3-turn Gemini conversation smoke test** on a disposable temp DB sending `"Test"`, `"My name is <Owner> going forward"`, and `"Hey, what can you help me with?"` — verify `0` items saved to DB, `preferred_name` saved to `user_profile`, and natural human Gemini replies!
6. Clean isolation grep verifying zero references outside `~/<slug>`, and zero secrets staged if initializing local git.

---

## FINAL HUMAN HANDOFF (SAVE THE PHONE FOR LAST!)

Only AFTER everything above is built and verified:
1. If Vercel mode was chosen, give me a copy-paste-ready prompt for Chrome/browser deployment (creating the single-repo Fine-Grained GitHub PAT with `Contents: Read & Write`, importing on Vercel, setting the 4 env vars, keeping Production Deployment Protection OFF so `/feed/<token>` works, and remembering to **Redeploy** whenever `DRYFTER_PASSCODE` changes).
2. Walk me through the **60-second Telegram phone pairing** last:
   - Create bot via `@BotFather` -> paste token into `.env` (never echo token back in chat!).
   - Start `scripts/telegram_id.py` (if the owner sends the pairing phrase slightly after timeout, check `getUpdates` cleanly, save `ALLOWED_TELEGRAM_USER_ID`, and advance `offset` so the pairing phrase isn't processed by the bot!).
   - Start the 24/7 services, verify live `last_poll_ok` in `state/health.json`, run `scripts/pin_dashboard.py` once the web URL is live, and give me the exact ready-to-paste **Gemini Notebook `/feed/<token>` URL**.
```
