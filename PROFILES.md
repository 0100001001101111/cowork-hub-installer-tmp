# Hub Edition Presets — Personal vs. Work

Use this guide when choosing the preset in Phase 0 of [CLI_INSTALLER_PROMPT.md](./CLI_INSTALLER_PROMPT.md).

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

Best for founders, consultants, engineers, managers, or anyone juggling clients, meetings, research links, voice follow-ups, and action items.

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

## Budget & Hardware Guide (<= $20/month & MacBook vs. Always-On Host)

| Setup | Est. Monthly Cost | 24/7 When Laptop Closed? | Voice Notes + Vision | Best For |
|---|---:|---|---|---|
| **$5 Linux VPS + Gemini API** | **~$8–$12/mo** | **Yes (true 24/7)** | Native (fast 1–2s) | **Best for MacBook users** who want reliable work reminders away from their desk and zero laptop RAM drain |
| **Google AI / Antigravity Sub (`agy` CLI)** on Mac | **$20/mo** | Only when Mac is awake | Native (text, screenshots, voice) | Mac Mini / docked MacBook users who also want Gemini & NotebookLM Pro (pair with ChatGPT Free in browser) |
| **ChatGPT Plus Sub (`codex` CLI) + local `mlx-whisper`** on Mac | **$20/mo** | Only when Mac is awake | `codex` (text + screenshots) + local `mlx-whisper` (voice) | Mac users who already pay for ChatGPT Plus and want zero extra spend |

### Guardrails for Local Models & Work MacBooks
- **Never degrade user-facing replies:** Keep frontier models in charge of every conversational reply, work question, meeting synthesis, and screenshot read.
- **Local Whisper is safe:** `mlx-whisper` / `faster-whisper` uses ~300 MB RAM only while transcribing a voice memo (~1s on Apple Silicon) and runs 100% offline.
- **Skip Ollama LLMs on 8–16 GB work laptops:** Running a 5–10 GB local LLM alongside Chrome/Zoom/Slack slows down the machine. Only enable split-brain local background tagging (`Inbox` sorting) on hosts with **24 GB+ RAM**.
- **MacBook sleep note:** If hosted on a laptop instead of a Mac Mini or $5 VPS, Telegram queues messages safely while asleep, but reminders and replies pause until the lid opens.
