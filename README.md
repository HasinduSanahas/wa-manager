# WA Manager — WhatsApp Message Manager

A single-file web app for a small business to manage contacts and send WhatsApp
messages from one place. Built with HTML + Tailwind CSS (CDN) + Alpine.js (CDN).
Sinhala + English UI, mobile responsive, Sinhala text renders with Noto Sans Sinhala.

**Demo mode works for anyone without login.** Just open `index.html` (or the hosted link).

## Features

- **Dashboard** — contacts, sent today, success rate, opt-outs, reminders, recent activity
- **Contacts** — add / edit / delete, CSV import & export, tags, search, filter by tag,
  multi-select, opt-out flag (opted-out contacts are always skipped before sending),
  stored in `localStorage`, seeded demo contacts (test numbers only)
- **Compose** — `{{name}}`, `{{phone}}`, `{{tag}}`, `{{note}}` variables, live
  WhatsApp-style phone preview, character count, save/load templates, quick replies
- **Demo mode** — opens a `wa.me` link per contact with the personalized message;
  bulk queue with Open WhatsApp → Mark sent & next / Skip
- **API mode** — WhatsApp Cloud API test-number sending
  (`POST https://graph.facebook.com/v21.0/{phone-number-id}/messages`),
  password (PIN) protected settings, per-contact status + error handling,
  optional proxy URL for CORS
- **History** — every send logged (contact, mode, status, time, message),
  search/filter, CSV export, clear
- **Extras** — scheduled reminder list, quick replies, opt-out check before sending

## Run locally

```bash
# any static server, e.g.
npx serve .
# or simply open index.html in a browser
```

## Hosting (required for submission)

### Option A — GitHub Pages
1. Create a GitHub repo and push `index.html` (+ this README).
2. Repo → Settings → Pages → Source: `main` branch, `/ (root)`.
3. Your live link: `https://<username>.github.io/<repo>/`
4. Demo mode is usable by anyone without login. In API mode the user types their
   own token; it is kept only in `sessionStorage` and never saved.

### Option B — Vercel
1. Import the repo at vercel.com (framework preset: Other, no build command).
2. Deploy — you get a `https://<project>.vercel.app` live link.
3. Recommended for API mode: add a serverless function (e.g. `api/send.js`) that
   reads the token from an **Environment Variable** (`WHATSAPP_TOKEN`) and forwards
   to the Graph API, then paste `https://<project>.vercel.app/api/send` into the
   app's **Proxy URL** field. The app POSTs `{ phoneNumberId, to, message }` as JSON.
   Password-protect API mode (the app already PIN-protects its settings panel).

## Getting a WhatsApp Cloud API test number + token

1. Go to <https://developers.facebook.com> → My Apps → Create App (type: Business).
2. Add the **WhatsApp** product to the app.
3. Open **WhatsApp → API Setup**. You will see a free **test number**, its
   **Phone number ID**, and a temporary **access token** (valid ~24h).
4. Under "To", add and verify your own mobile number — the test number can only
   message verified recipient numbers (up to 5).
5. In WA Manager: **API settings** → set a PIN → paste the token + Phone number ID →
   **Send test to preview contact**.
6. For a permanent token later: Business Settings → System Users → generate a
   token with `whatsapp_business_messaging` permission. Never commit it to git.

> Note: calling `graph.facebook.com` directly from a browser can be blocked by
> CORS in some setups. If that happens, use the Proxy URL field (Vercel function
> above). The app shows the exact API error in History either way.

## Security notes

- The API token is **never** in the code, the repo, or `localStorage`.
  It lives only in `sessionStorage` (cleared when the tab closes) and can be
  wiped instantly with **Lock & clear token**.
- API settings are PIN-protected (SHA-256 hashed PIN; the PIN itself is not stored).
- All user input is rendered through Alpine `x-text` (escaped) — no `innerHTML`
  injection from contact names/messages.
- Bulk sends ask for confirmation; opted-out contacts are skipped automatically.
- Demo data uses test numbers only (`9477000000x`). Do not use real customer
  numbers in the demo.

## Submission checklist

- [ ] Live link (Vercel or GitHub Pages) — demo mode opens without login
- [ ] GitHub repo link (no token anywhere in the repo — check git history too)
- [ ] 2-minute video showing a message sent via **API mode** to the test number
- [ ] Deadline: **28 Dec 2026, 12:00 noon**
