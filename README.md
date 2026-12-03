# mail — a quieter inbox

A minimal, free email client. The anti-Gmail: no cards, no borders, no labels.
Data is the layout; everything lives in two full-width bars. Built to the rules
in [`design_system_handbook.md`](design_system_handbook.md).

It's a **fully client-side** email client: sign in with Google (the only
option) and read, send, and reply to **real email** through Gmail — all OAuth
and Gmail API calls happen in the browser. There is **no backend and no
server-side storage**; your session lives in your browser's `localStorage` and
survives closing the tab and coming back weeks later.

## Deploy to GitHub Pages (or any static host)

1. Push `index.html` to a GitHub repo.
2. Repo settings → Pages → deploy from the branch (root folder). You get
   `https://<user>.github.io/<repo>/`.
3. **Google Cloud Console** → Credentials → your OAuth 2.0 Client ID (Web
   application):
   - Add `https://<user>.github.io/<repo>/` to **Authorized redirect URIs**
   - Add `https://<user>.github.io` to **Authorized JavaScript origins**
4. **Put your client ID in the app.** `index.html` ships with a placeholder:
   ```js
   var CLIENT_ID = '##GOOGLE_OAUTH_CLIENT_ID##';
   ```
   Replace `##GOOGLE_OAUTH_CLIENT_ID##` with your own client ID. The same file
   exists at `deploy/index.html` — update **both**, or whichever one you publish,
   or that copy cannot sign in. A browser OAuth client ID is public by design
   (there is no client secret in this app), but sign-in fails until you swap it in.
5. That's it. `index.html` picks the right redirect URI automatically: it uses
   `location.origin + location.pathname` on any non-localhost host.

### Local development

```
python3 -m http.server 3000   # any static server works — no build step, no backend
```

Open http://localhost:3000. The only console setup needed is the
`http://localhost:3000/auth/callback` redirect URI (already registered) and
`http://localhost:3000` as a JavaScript origin.

## How it works

- **Auth** — OAuth 2.0 Authorization Code + **PKCE** in the browser. The
  verifier lives in `sessionStorage` for the duration of sign-in; the client ID
  is public by design (no secret exists in the app). Tokens (access +
  refresh) are stored in `localStorage` under `mail-tokens`; access tokens are
  silently refreshed from the refresh token.
- **Gmail API** — the app calls Gmail directly from the browser
  (`gmail.modify` scope): inbox, sent, send, and mark-as-read. Message fetches
  run with bounded concurrency so a full mailbox loads in ~2s.
- **Threads** — inbox merges your sent replies into conversations; replying
  passes the thread id so Gmail threads it server-side too.
- **Sending** — lands you back in Inbox; the thread rises with latest activity.

## What works

- Sign-in screen (Google only), persistent across closes
- Real inbox with unread counts, real sent folder
- Read: open a thread, click the name/email/time to cycle
- Reply (threaded), compose, send
- Search across the current folder

## Google verification — read this before going public

`gmail.modify` is a **restricted scope**. For a *public* app (anyone can sign
in), Google requires OAuth app verification — including an **annual paid
security assessment** by a Google-approved third party. Before verification:

- You can publish the app (OAuth consent screen → Publish) and anyone can sign
  in, but Google shows an "unverified app" interstitial each time and caps the
  app at ~100 users.
- The "personal use" exception only applies if you're the only user.

See `design_system_handbook.md`'s sibling notes or the Google OAuth docs for
the full verification process. For a personal or small-circle app, publishing
and accepting the interstitial is the standard path.

## Files

- `index.html` — the entire app (views, styles, OAuth, Gmail client)
- `.gitignore` — keeps `config.json` / `data/` (old server-era files) out of git
