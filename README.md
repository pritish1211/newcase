
# Bosch Web‑PPT (Vercel‑ready)

### Local
1) Install: `npm i`
2) Run: `npm run dev` → open http://localhost:5173
3) Build: `npm run build` → output in `dist/`

### Deploy to Vercel
- Import this folder as a new Vercel project.
- Framework preset: **Vite** (or Other).
- Build command: `npm run build`
- Output directory: `dist`
- Root directory: repository root.
- `vercel.json` already adds SPA fallback so refresh on any slide won't 404.

### Notes
- Tailwind via CDN is included in `index.html` so styles work without setup.
- Edit `src/App.jsx` to change slide text and chart data.
