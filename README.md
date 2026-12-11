# Raj ❤️ Vahida — Ultra-Premium Royal Indian Digital Wedding Invitation

A full-stack luxury digital wedding invitation built with **React 18**, **Framer Motion**, **Vite**, and **Express + SQLite (`node:sqlite`)** for Render and Node.js hosting.

## Quick Start (Local Machine)

```powershell
npm install
npm start
```
Open **http://localhost:5000** in your browser.

## Deploy to Render (GitHub -> Render Web Service)

All files are structured cleanly in a single directory so uploading directly to GitHub works with zero missing subfolders:

1. Upload all source files (do **not** upload `node_modules/` or `dist/`) to your GitHub repository.
2. On **Render.com**, connect your GitHub repository as a **Web Service**:
   - **Runtime:** `Node`
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `node index.js` (or `node server/index.js` — both work automatically)
   - **Health Check Path:** `/api/health`
   - **Environment Variable:** `NODE_VERSION` = `22`

## Editing Wedding Details & Placeholders

Edit `weddingConfig.js` before pushing to GitHub, or click **Studio** inside the live site to edit dates, portraits, ceremonies, venue/Google Maps, and view/export saved RSVPs as CSV.
