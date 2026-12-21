# Getting started

## What you need

- Node 22 or newer
- pnpm (`corepack enable`)
- A Google Cloud project with the **Google Sheets API** turned on
- A **service account** that can edit the "Daily Assessments" sheet
- A Google OAuth client for "Sign in with Google"

You don't need Docker on your computer.

## First-time set-up

1. In Google Cloud Console, turn on the Google Sheets API.
2. Create a service account, download its JSON key and save it as `service-account.json` in the repository folder.
3. Share the sheet with the service account's email (`…@…iam.gserviceaccount.com`) as **Editor**.
4. Copy the settings file and fill it in:
   ```sh
   cp .env.example .env   # GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, SESSION_SECRET, SHEET_ID
   ```

Never commit `.env`, `service-account.json` or the Google `client_secret_*.json` file. All three are in `.gitignore`.

## Run it

```sh
pnpm install
pnpm dev        # web on http://localhost:5173, API on http://localhost:3000
```

On first start the server adds the `App Users`, `App Settings`, `App Quizzes`, `App Answers` and `App Waitlist` tabs to the sheet. It reads questions from `Repo` (only rows with Status `Active`) and notes from `Study Notes`, and re-reads them every 5 minutes. It never changes your other tabs.

**Run only one server against the sheet at a time.** It keeps the data in memory and writes changes through in order. Don't edit the `App …` tabs by hand while it runs.

## Checks

```sh
pnpm typecheck
pnpm test
pnpm build && pnpm start   # production build; the API also serves the web app
```

## Deploying (Fly.io)

Fly builds the image on its own servers from the `Dockerfile`.

1. Keep exactly one machine: `fly scale count 1 -a linked-it`.
2. Set the secrets once:
   ```sh
   fly secrets set -a linked-it SHEET_ID=... SESSION_SECRET=... GOOGLE_CLIENT_ID=... GOOGLE_CLIENT_SECRET=... \
     APP_URL=https://linked-it.fly.dev GOOGLE_REDIRECT_URI=https://linked-it.fly.dev/auth/google/callback
   fly secrets set -a linked-it GOOGLE_SERVICE_ACCOUNT_JSON="$(cat service-account.json)"
   ```
3. Add `https://linked-it.fly.dev/auth/google/callback` to the OAuth client's authorised redirect URIs.
4. `fly deploy`.