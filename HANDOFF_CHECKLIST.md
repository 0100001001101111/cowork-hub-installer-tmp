# Quick Human-Only Handoff Checklist

Everything technical is handled automatically by the CLI. These are the **only short human steps** (total ~4–5 minutes):

---

## 0. Optional Free AI Overflow Keys (2 Minutes, $0, No Credit Card)

Recommended for day-to-day work setups so hitting a 5-hour Google AI Pro cap never stalls her day:

1. **Groq Free API (Best #1 overflow, fast & private-friendly):**
   - Sign in at `https://console.groq.com` -> **API Keys** -> Create key -> paste into `.env` as `GROQ_API_KEY`.
2. **Google AI Studio Free API (Optional — non-NDA tasks only!):**
   - Sign in at `https://aistudio.google.com/apikey` -> Create API key -> paste into `.env` as `GEMINI_API_KEY`.
   - *Skip this key if her hub handles NDA/client-confidential work, because Google's free API tier may use inputs to improve products (outside EEA/UK/CH).*
3. **OpenRouter Free API (Optional 3rd overflow):**
   - Sign in at `https://openrouter.ai/keys` -> Create key -> paste into `.env` as `OPENROUTER_API_KEY` (50 free requests/day with no card; a one-time $10 credit unlocks 1,000 free requests/day on `:free` models).

*(Never print or paste live API keys back into chat once saved in `.env` with `chmod 600`.)*

---

## 1. Optional Vercel Deploy (Paste Into ChatGPT/Browser Agent in Chrome)

Replace `<GITHUB_OWNER>/<REPO_NAME>`, `<PASSCODE>`, and `<FEED_TOKEN>` with the values printed by your CLI:

```text
Deploy my private Vercel app for `<GITHUB_OWNER>/<REPO_NAME>` (branch `main`):

1. On GitHub -> Settings -> Developer settings -> Personal access tokens -> Fine-grained tokens -> Generate new token:
   - Name: `<REPO_NAME>-vercel`
   - Repository access: Only select repositories -> `<GITHUB_OWNER>/<REPO_NAME>`
   - Repository permissions -> Contents: Read and write (everything else: No access)
2. On Vercel -> Add New -> Project -> Import `<GITHUB_OWNER>/<REPO_NAME>` (Root `./`, Framework `Other`).
3. Add 4 Environment Variables (Production + Preview):
   - `GITHUB_REPO` = `<GITHUB_OWNER>/<REPO_NAME>`
   - `GITHUB_TOKEN` = (token from step 1 — never print it in chat)
   - `DRYFTER_PASSCODE` = `<PASSCODE>`
   - `DRYFTER_FEED_TOKEN` = `<FEED_TOKEN>`
4. Deploy. Under Settings -> Deployment Protection, confirm Vercel Authentication is OFF for Production (the app has its own passcode screen, and Gemini/NotebookLM needs `/feed/<FEED_TOKEN>`).
5. Verify:
   - Homepage shows passcode unlock screen (no data visible)
   - Unlocking with `DRYFTER_PASSCODE` loads all tabs
   - `/feed/<FEED_TOKEN>` shows the dated tables while locked
6. Reply with ONLY the deployed `https://<domain>.vercel.app` URL.
```

> **Reminder:** Whenever you change `DRYFTER_PASSCODE` in Vercel later, open **Deployments -> `...` -> Redeploy** so the new passcode goes live.

---

## 2. Final 60-Second Phone Pairing (Save for Last)

1. In Telegram's top **Search bar**, open **`@BotFather`** (blue verified check) -> `/newbot` -> copy the bot token to the CLI.
2. On the **owner's phone**, search `@<new_bot_username>`, tap **Start**, and send the one-time pairing phrase printed by the CLI (`pair ...`).
3. Hand the phone back—the CLI saves their numeric ID, clears the pairing message, starts the services, and auto-pins their dashboard link at the top of their Telegram chat.
4. *(Optional)* In their Gemini Notebook / NotebookLM, add `https://<domain>.vercel.app/feed/<FEED_TOKEN>` as a Website source (best for non-NDA work or personal hubs; saves `agy` CLI quota for Q&A!).
