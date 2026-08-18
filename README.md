# Samay Das — Application CV

An interactive, single-page resume for Samay Das, styled as a software package's changelog — career history read like release notes, quantified achievements shown as diff-style stat badges.

**Live:** https://samaydas12.github.io/samay-das-cv/

## Why this instead of a PDF
- One dependency-free HTML file — no build step, loads instantly
- Links straight to live, working project demos (not just a description)
- Easy to update: edit `index.html`, commit, push — live in under a minute via GitHub Pages

## Structure
- **Manifest (hero)** — name, role, one-line summary, contact
- **Dependencies** — technical skills, grouped like a package manifest
- **Changelog** — work experience, most recent first, versioned v2.0.0 → v4.0.0
- **Modules** — projects, including the live Bank Loan Management System
- **Credentials** — certifications and education

## Editing
Everything lives in `index.html` — content in the HTML body, design tokens at the top of the `<style>` block (`:root` custom properties). No `npm install` required.

## Deployment
Hosted on **GitHub Pages** (Settings → Pages → source: `main` branch, `/root`) — free, no cold starts, no server to keep warm.
