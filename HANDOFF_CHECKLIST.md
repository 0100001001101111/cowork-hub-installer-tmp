# Quick Human-Only Handoff Checklist

Everything technical is handled automatically by the CLI. These are the **only 2 moments** that require a human click (total ~3–4 minutes):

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
3. Hand the phone back—the CLI saves their numeric ID, clears the pairing message, starts the 24/7 services, and auto-pins their dashboard link at the top of their Telegram chat.
4. *(Optional)* In their Gemini Notebook / NotebookLM, add `https://<domain>.vercel.app/feed/<FEED_TOKEN>` as a Website source.
