# Getting Started with HyperEdit (ClipWise)

A new-user guide to running HyperEdit on your own machine — what it is, where to put your
API keys, and how to start it. No prior setup knowledge assumed.

---

## 1. What HyperEdit is

HyperEdit (internal name **ClipWise**) is an **AI-powered video editor that runs in your browser**.
You drop in clips and images, then edit on a timeline — but the heavy lifting is driven by AI and
motion-graphics tooling:

- **AI Prompt Panel** — describe an edit in plain English; Google **Gemini** interprets it.
- **Timeline + Video Preview** — trim, arrange, and preview clips.
- **Motion Graphics** — animated titles, shapes and effects powered by **Remotion**.
- **Asset Library + GIF Search** — manage uploads and search GIPHY for GIFs.
- **FFmpeg processing** — trimming/encoding runs through a small local FFmpeg helper.

**Tech under the hood:** React 19 + Vite (frontend), Cloudflare Workers + Hono (backend),
Remotion (motion graphics), FFmpeg (media processing). It's a [Mocha](https://getmocha.com) app.

---

## 2. Prerequisites

- **Node.js 18+** and npm — https://nodejs.org
- A terminal (PowerShell, Terminal, or VS Code's built-in terminal)
- **API keys** (free tiers are fine to start) — see step 4

---

## 3. Install

From the project folder (`hyperedit/hyperedit`):

```bash
npm install --legacy-peer-deps
```

> `--legacy-peer-deps` is **required** — without it npm errors out on a Vite 7 peer-dependency
> conflict.

---

## 4. Where to put your API keys  ⭐

Create a file named **`.dev.vars`** in the project root (same folder as `package.json`).
This is Cloudflare's local-secrets file — it is git-ignored, so your keys never get committed.

```ini
# .dev.vars  — your local API keys (do NOT commit this file)

# Google Gemini — powers the AI editing / prompt features (REQUIRED)
GEMINI_API_KEY=your_gemini_key_here

# GIPHY — powers the GIF search panel (optional, only if you use GIF search)
GIPHY_API_KEY=your_giphy_key_here

# Mocha platform — user accounts / auth (required for sign-in features)
MOCHA_USERS_SERVICE_API_URL=your_mocha_url_here
MOCHA_USERS_SERVICE_API_KEY=your_mocha_key_here
```

**Where to get each key:**

| Key | Get it from | What breaks without it |
|-----|-------------|------------------------|
| `GEMINI_API_KEY` | [Google AI Studio](https://aistudio.google.com/apikey) — free | The AI prompt panel won't work |
| `GIPHY_API_KEY` | [GIPHY Developers](https://developers.giphy.com/dashboard/) — free | GIF search shows an error |
| `MOCHA_USERS_SERVICE_*` | Your [getmocha.com](https://getmocha.com) app dashboard | Sign-in / user features |

> Cloudflare bindings **R2_BUCKET** (file storage) and **DB** (D1 database) are configured in
> `wrangler.json`, not in `.dev.vars`.

---

## 5. Run it (two terminals)

HyperEdit needs **two processes running at once** — the web app and the FFmpeg helper.

**Terminal 1 — the app:**
```bash
npm run dev
```
Opens at **http://localhost:5173**

**Terminal 2 — the FFmpeg server:**
```bash
npm run ffmpeg-server
```
Runs on **port 3333** (handles video trimming/encoding).

Then open **http://localhost:5173** in your browser. That's HyperEdit running.

---

## 6. Other useful commands

```bash
npm run build      # Production build (TypeScript + Vite)
npm run check      # Full validation: type-check + build + Cloudflare deploy dry-run
npm run lint       # ESLint
npm run cf-typegen # Regenerate Cloudflare Worker types after changing bindings
```

---

## 7. Troubleshooting

- **`npm install` fails** → you forgot `--legacy-peer-deps`.
- **AI panel errors** → `GEMINI_API_KEY` missing/invalid in `.dev.vars`. Restart `npm run dev` after editing `.dev.vars`.
- **GIF search error mentioning `GIPHY_API_KEY`** → add that key to `.dev.vars`.
- **Video trim/export does nothing** → the FFmpeg server isn't running. Start `npm run ffmpeg-server` in a second terminal.
- **Keys not picked up** → `.dev.vars` must be in the project root and you must restart the dev server.

---

## 8. Deploying

This is a Cloudflare Workers app. Production secrets are set with Wrangler (not `.dev.vars`):

```bash
npx wrangler secret put GEMINI_API_KEY
# repeat for each key, then:
npm run build
npx wrangler deploy
```
