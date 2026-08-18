# Samay Das — Living CV

An editable, single-page CV application — no backend, no build step, one HTML file.

**Live:** https://samaydas12.github.io/samay-das-cv/

## What it does
- **Edit in place** — click **✎ Edit** and every section (profile, skills, experience, projects, education) becomes editable: add/remove entries, rewrite bullets, add achievement stats. Changes auto-save to your browser (`localStorage`).
- **📄 Generate One-Page CV** — compiles whatever data is currently in the app into a clean, dense, single-page resume and opens the browser print dialog (choose "Save as PDF" for a downloadable file).
- **⬇ backup / ⬆ restore** — export your CV data as a `.json` file, or restore from one. Useful for moving your data between browsers/devices, or just keeping a version history.
- **⬇ site** — downloads a complete, self-contained `index.html` with your current data baked in as the default. Replace the repo's `index.html` with this file (or send it back for a redeploy) to update what visitors see on the live link.

## Why this design
- **Lightweight**: vanilla HTML/CSS/JS, no framework, no `npm install`, no build step. Opens instantly, editable from any device with a browser.
- **No backend**: this is a static site, so live edits persist per-browser via `localStorage`. The **⬇ site** button is the bridge between "editing on my phone" and "what's live on the public link."
- **Design**: styled as a software changelog — career read like release notes (v2.0.0 → v4.0.0), quantified wins shown as diff-style stat badges (▲27% throughput, ▼15% downtime) — because that's genuinely how this CV's owner thinks about his own work.

## Updating the live site
1. Open the live link, click **✎ Edit**, make your changes (they auto-save locally as you go).
2. When ready to publish, click **⬇ site** to download the updated `index.html`.
3. Replace this repo's `index.html` with the downloaded file, commit, and push — GitHub Pages redeploys automatically.
