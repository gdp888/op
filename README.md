# OPN Chat

Free, privacy-first online tools for messengers and everyday tasks: WhatsApp / Telegram /
Signal / Viber / KakaoTalk / Instagram links, QR codes, text formatting, PDF merging,
time zones, Pomodoro and more. Everything runs in the browser — no accounts, no uploads.

- **Production:** https://opnchat.net
- **Stack:** [Astro](https://astro.build) 5 (static output) + TypeScript, no server runtime
- **Languages:** English (default), Russian, Spanish, Portuguese (BR), Indonesian, German, Arabic

## Getting started

Requirements: Node.js 20+ and npm.

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # static output in dist/
npm run preview  # serve the built site
```

Deployment is automatic: every push to `main` is built and published by Vercel.

## Project structure

```text
src/
  components/        shared UI (header, footer, breadcrumbs, SEO head, layout pieces)
  tools/             tool implementations, grouped by product category
    messengers/        WhatsApp, Telegram, Viber, Signal, KakaoTalk, Instagram
    links/             WhatsApp / Telegram link generators
    whatsapp-tools/    chat widget, text formatter, broadcast, quick replies
    text/              fancy text, word counter, notepad, text composer
    utilities/         QR, password, unit converter, emoji picker, PDF merger,
                       Pomodoro, sleep calculator, time zones, color picker
  pages/             routes: root pages are English, [lang]/ mirrors them
  layouts/           base page layout
  i18n/              UI strings per locale and helpers
  data/              static data (time zones)
  content/blog/      Markdown blog posts
public/              static assets (fonts, icons, service worker, robots.txt)
worklog/             development journal, research notes, screenshots and archives
```

## Adding a new tool

1. Create the content component in the matching `src/tools/<category>/` folder.
2. Add the English route in `src/pages/<tool>/index.astro` and the localized
   wrapper in `src/pages/[lang]/<tool>/index.astro`.
3. Add UI strings for every locale in `src/i18n/locales/`.
4. Link it from the hub (`src/components/HubContent.astro`) and the sidebar.

## Worklog

`worklog/` is the project journal: changelog, roadmap, decisions, known issues,
site map and tips. Older research dumps, screenshots and session artifacts live in
`worklog/research/`, `worklog/screenshots/` and `worklog/archive/`.
