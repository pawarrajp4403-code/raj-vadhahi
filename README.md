# Raj ❤️ Vahida — Ultra-Premium Royal Indian Digital Wedding Invitation

A full-stack luxury digital wedding invitation built with **React 18**, **Framer Motion**, **Vite**, and **Express + SQLite (`node:sqlite`)** for Render and Node.js hosting.

## Features

- **Royal Indian Wedding Aesthetic:** Royal Burgundy, Champagne Gold, Ivory White, Soft Blush Pink & Deep Maroon palette with rotating mandalas, floating flower petals, and gold-foil typography.
- **Interactive 3D Opening Envelope:** Golden wax seal (`R♥V`) and *"OPEN INVITATION"* button that animate into the full-screen Hero reveal.
- **Couple Portraits & Photo Gallery:** Separate editable groom/bride portrait arches, plus a full-width horizontal sliding gallery with touch-swipe support and full-screen lightbox.
- **Live Countdown & Ceremonies:** Real-time Days/Hours/Minutes/Seconds countdown and 5 ceremony cards (*Haldi*, *Mehendi*, *Sangeet*, *Wedding*, *Reception*) with clearly marked editable placeholders.
- **Venue & Google Maps:** Honest placeholder card until real venue coordinates/address are provided, automatically enabling Google Maps embed & *Get Directions*.
- **Functional RSVP & Studio Manager:** Live RSVP form (`POST /api/rsvp`) backed by SQLite (with atomic JSON fallback), plus an in-app Studio Editor to customize dates, portraits, ceremonies, venue, families, and export RSVPs as CSV.
- **Indian Instrumental Audio, PDF & Sharing:** Opt-in Raga Tanpura/Sitar background music (no autoplay), A4 PDF invitation export, link sharing, and floating WhatsApp share (`?guest=1`).

## Quick Start (Local Machine)

1. **Install dependencies:**
   ```powershell
   npm install
   ```
2. **Build & start the full-stack server (Frontend + SQLite RSVP Database):**
   ```powershell
   npm start
   ```
   Open **http://localhost:5000** in your browser.

3. **Development mode (Hot Reload):**
   Run in two separate terminals:
   ```powershell
   npm run server
   npm run dev
   ```

## Deploy to Render (GitHub -> Render Web Service)

This repository includes `render.yaml` and `package.json` (`engines.node >= 22.5.0`):

1. Push all files in this folder (excluding `node_modules/`, `dist/`, `server/data/*.sqlite`) to a GitHub repository.
2. On **Render.com**, click **New + -> Web Service** (or **Blueprint**) and select your GitHub repository.
3. Settings:
   - **Runtime:** `Node`
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `node server/index.js`
   - **Health Check Path:** `/api/health`
   - **Environment Variable:** `NODE_VERSION` = `22`

## Editing Wedding Details & Placeholders

1. **Source Configuration File:** Edit `src/config/weddingConfig.js` directly before pushing to GitHub.
2. **In-App Studio Editor:** Click **Studio** in the top navigation bar (or **Customize Invitation & View RSVPs** in the footer) to edit details live and export saved RSVPs as CSV.
3. **Guest Share Mode:** Sharing via the **WhatsApp** or **Share** buttons automatically appends `?guest=1`, presenting guests with a pure invitation view without editor buttons.
