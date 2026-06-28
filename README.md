# Meditate — Minimalistic Timer App

A calm, Apple-inspired meditation countdown timer with a neumorphic UI. Built for personal daily practice.

---

## Features

- **Zen Circle ring** — SVG progress ring animates as time counts down
- **Preset durations** — 5, 10, 20, 30 min, or any custom duration up to 120 min
- **Completion bell** — Tibetan bowl sound synthesised via Web Audio API (no audio files)
- **Mute toggle** — silence the bell if you prefer stillness
- **Dark mode** — auto-adapts via `prefers-color-scheme`
- **Neumorphic design** — soft lavender clay surface, Lora + Raleway typography
- **Fully responsive** — works on mobile, tablet, and desktop

---

## Project Structure

```
meditate-timer/
├── public/
│   └── index.html      # Full app (HTML + CSS + JS, self-contained)
├── server.js           # Express server
├── package.json
├── vercel.json         # Vercel deployment config
├── .gitignore
└── README.md
```

---

## Run Locally

**1. Install dependencies**

```bash
npm install
```

**2. Start the server**

```bash
npm start
```

**3. Open in browser**

```
http://localhost:3000
```

---

## Deploy to Vercel

### Option A — Vercel CLI (recommended)

```bash
# Install Vercel CLI globally (once)
npm install -g vercel

# Deploy from project root
vercel
```

Follow the prompts — Vercel will detect the config automatically. Your app will be live at a URL like `https://meditate-timer-xyz.vercel.app`.

**To deploy to production:**

```bash
vercel --prod
```

### Option B — Vercel Dashboard (no CLI)

1. Push this project to a GitHub repository
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import your GitHub repo
4. Leave all settings as default — Vercel reads `vercel.json` automatically
5. Click **Deploy**

---

## Environment Variables

No environment variables are required. The app runs entirely in the browser.

If you want to change the default port locally, set:

```bash
PORT=8080 npm start
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Server | Node.js + Express |
| Frontend | Vanilla HTML / CSS / JS |
| Fonts | Google Fonts (Lora, Raleway) |
| Sound | Web Audio API |
| Hosting | Vercel |

---

## License

MIT
