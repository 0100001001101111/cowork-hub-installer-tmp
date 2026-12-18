# Reusable Personal & Work AI Hub Templates

Drop this repo into any coding CLI (`agy`, `codex`, or `claude`) on the target machine. The agent will inspect the computer, ask 5–6 quick setup questions, and build, test, and wire the whole assistant hands-off.

## Quick Start (Drop Right Into a Coding Chat)

Paste this message directly into `agy`, `codex`, or `claude` on the target machine:

```text
Read https://github.com/0100001001101111/cowork-hub-installer-tmp (start with README.md and PROFILES.md).
Help me pick the right template for my day-to-day work tasks (Hub, Cowork, or both), run Phase 0 inspection on my machine, and ask me the short intake questions before installing anything.
```

*(If your CLI cannot browse URLs directly, clone the repo first with `git clone https://github.com/0100001001101111/cowork-hub-installer-tmp.git` or paste the prompt block from the file you want below.)*

## Which Template Should I Use?

| Want | Use This File | Best For |
|---|---|---|
| **Capture Hub + Private Vercel Dashboard + Gemini Notebook Feed** | [CLI_INSTALLER_PROMPT.md](./CLI_INSTALLER_PROMPT.md) | Structured daily work hub (`Work`: Clients, Projects, Meetings, Action Items, self-tidying `Inbox`, morning/EOD briefs) or ADHD-friendly life hub (`Personal`: Clothes, Skincare, Travel, price watchers, `Random` drawer), with Telegram voice/screenshot/link capture and a passcode-locked web dashboard. |
| **"Claude Cowork"-Style Local File & Document Assistant (Hermes)** | [COWORK_HERMES_INSTALLER_PROMPT.md](./COWORK_HERMES_INSTALLER_PROMPT.md) | Active MacBook work coworker inside `~/Cowork/` that reads PDFs, Excel/CSVs, and Word docs via Python, sorts messy folders, drafts emails into `Drafts/`, and archives originals—without auto-sending anything. |
| **Full Work Stack (Both Side-by-Side)** | Run both prompts in separate isolated folders (`~/<work-hub>` + `~/Cowork`) | People who want mobile Telegram capture + reminders + web dashboard **and** a local MacBook document/spreadsheet coworker. |

## Stretching a $20/mo Plan (Free AI + Local Models)

See [PROFILES.md](./PROFILES.md) for the full breakdown of how to make a **$20/mo Google AI Pro (`agy`)** plan last all week on day-to-day work tasks:
- **Zero-token shortcuts** for routine commands (`done`, `list`, `undo`, duplicate links, digests)
- **Fast vs. Deep Gemini tiering** (Flash / `--effort low` for routine sorting; Pro/Neon only for heavy work) + **NotebookLM** for Q&A over saved items
- **$0/mo cloud overflow** (Groq free tier, optional Google AI Studio free tier for non-NDA tasks, OpenRouter `:free`)
- **$0/mo local helpers** (`mlx-whisper` for offline voice notes + optional auto-unloading Ollama/MLX models like `gemma3:4b` or `qwen3.5:9b` for NDA/offline files on 16 GB+ Macs)

## Supporting Guides
- [PROFILES.md](./PROFILES.md) — `Personal` vs. `Work` presets, $20/mo quota-stretching stack, free AI overflow tiers, MacBook sleep caveats, and RAM guardrails for local models.
- [HANDOFF_CHECKLIST.md](./HANDOFF_CHECKLIST.md) — Optional 2-minute free API keys + the 2 human-only steps (Chrome Vercel deploy prompt + 60-second Telegram phone pairing).
