# BriefReady

BriefReady turns unstructured project requests into an editable project brief, evidence-linked requirements, a deliverables checklist, and client follow-up questions. Request processing runs entirely in the browser.

## Run locally

Requirements: Node.js 18 or newer and npm.

```bash
npm install
npm run dev
```

Create a production build with `npm run build`; preview it with `npm run preview`.

## Architecture

- `src/engine.ts` is a deterministic, client-side extraction engine. It analyzes sentences, matches page, feature, design, technical, content, date and responsibility language, flags vague terms, and adds missing decision prompts. Extracted details retain their source quotation.
- `src/App.tsx` contains the landing page, dashboard, request composer, results tabs, editable brief, checklist, question list, saved briefs, settings and browser exports.
- `src/style.css` and `src/landing.css` define the responsive light/dark interface.
- Briefs and theme preference persist in browser `localStorage`; no account or external analysis service is used.

## Features

- Confirmed, unclear and missing requirements with source quotations and review status.
- Editable brief sections, original request comparison, deliverables checklist, and prioritized follow-up questions.
- Saved brief search, deletion confirmation, copy actions, TXT/PDF printing export, and JSON data backup.
- Responsive dashboard, theme switch, local privacy notice, empty states, character validation, progress indicator and toast feedback.

## Deploy to Vercel

Import this repository into Vercel and use the Vite preset. The build command is `npm run build` and the output directory is `dist`. This is a static single-page app and requires no environment variables. Enable SPA fallback/rewrites if your Vercel configuration does not route unknown paths to `index.html` (BriefReady uses hash navigation).

## Limitations and next steps

The analysis engine uses transparent keyword and sentence rules, so it can miss implied meaning or classify complex wording imperfectly. It does not infer budget, target audience, dates, or requirements from context. Review extracted items with the client. A future version could add an optional, consent-based AI adapter, import/export validation, and richer team collaboration without changing the local-first core.
