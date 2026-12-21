# Known Issues

Bugs, tech debt, and things that need fixing. Updated as we discover them.

## 🔴 Active bugs

### Mobile 320px horizontal overflow
**Where:** `/timezone/` and possibly other pages
**Cause:** `.timeline-header` has `min-width: 480px`, `.tl-bar` has `flex: 0 0 480px` — forces horizontal scroll on screens < 480px.
**Fix:** Add `overflow-x: auto` to `.timeline-wrapper` (already done) + reduce `min-width` to `360px` on `@media (max-width: 520px)`.
**Status:** NOT fixed in production. Re-checked 2026-12-01 at a 390px viewport: `/ru/timezone/` document width is 523px (clientWidth 523), i.e. the page still scrolls horizontally. The `overflow-x: auto` on `.timeline-wrapper` does not contain the `min-width`.

### `/sitemap-0.xml` times out
**Where:** `https://opnchat.net/sitemap-0.xml`
**Cause:** Unknown. `/sitemap-index.xml` responds instantly (182 bytes); `sitemap-0.xml` returned 0 bytes on 3 × 60 s timeouts via curl (2026-12-01, repeated 2026-12-02). Normal HTML pages also time out intermittently from curl but load in a browser.
**Fix:** Check Vercel deployment/edge logs. Could be build output size or an edge issue.
**Status:** Open — crawlers may not be receiving the URL list.

### Mobile: tool cards have no visible CTA
**Where:** hub page (`/`, `/ru/` etc.) at ≤ 390px
**Cause:** the "Открыть WhatsApp →" / "Open Telegram →" action link is hidden by a media query; only icon, title and description remain.
**Fix:** Keep a visible action row at the bottom of the card on mobile, or make the whole card a link with clear affordance.
**Status:** Open — the card looks non-clickable on phones.

### Broken SVG path in console
**Where:** `/ru/` (observed 2026-12-01)
**Cause:** `Error: <path> attribute d: Expected number, "… 1.1 1.2 2.3 1.8s1.8.8 2.1.9c.3.…"` — a malformed `d` attribute, the icon does not render.
**Fix:** Find the icon with the truncated path and restore it.
**Status:** Open.

### No custom events in analytics
**Where:** Vercel Analytics / Umami
**Issue:** "No custom events" — generating a link, copying it and downloading a QR are not measured. We cannot tell whether a tool works for a visitor.
**Fix:** Add Umami custom events (`link-generate`, `copy`, `qr-download`) on the core tool action.
**Status:** Open — blocks any product decision.

### Legacy WordPress URLs still in Yandex index
**Where:** `/news/зарплаты-в-дубае/`, `/apostil/*`, `/konsul/*`, `/service/translation/`, `/?p=1394`, `/?p=627`
**Issue:** 11 URLs from a previous WordPress site (not present in this repo; domain registered 2026-07-18, Wayback has no snapshots) return 404 in Yandex's 345-URL list.
**Fix:** Check "first discovered" dates in Webmaster; ideally answer 410. Vercel `redirects` only allows 3xx — 410 needs the legacy `routes` block.
**Status:** Open — low impact (3% of URLs), 404 is already correct.

### `/scheduler/` page is non-functional
**Where:** `/scheduler/` (WhatsApp Scheduler)
**Cause:** Tries to POST to `/api/scheduler` (doesn't exist, static output). Falls back to localStorage — but nobody sends the message. User thinks they scheduled a message, but nothing happens.
**Fix:** Either delete the page, or rewrite as "WhatsApp Reminder" (browser Notification API + setTimeout, user manually sends).
**Status:** User decision pending. See DECISIONS.md D2.

## 🟡 Tech debt

### Duplicate page wrappers (src/pages/ + src/pages/[lang]/)
**Issue:** Each tool has 2 files: `src/pages/<tool>/index.astro` (EN) + `src/pages/[lang]/<tool>/index.astro` (6 locales). 40+ files that do the same thing.
**Fix:** Merge into single file per tool using `getStaticPaths` with `params: { lang: lang === defaultLang ? undefined : lang }`.
**Status:** Not urgent, but adds maintenance overhead.

### Content collections on deprecated API
**Issue:** `src/content/config.ts` uses `type: 'content'` (Astro 5 deprecated). Should use Content Layer API with `loader: glob()`.
**Fix:** Migrate to `glob({ pattern: '**/*.md', base: './src/content/blog' })`.
**Status:** Works for now, will break in Astro 6.

### `useTranslations` has no type safety for missing keys
**Issue:** `ui[lang][key] || ui[defaultLang][key]` returns `undefined` if key missing in both. Renders as empty string. No warning in dev.
**Fix:** Add console.warn in dev mode when key is missing.
**Status:** Low priority — most keys exist in all locales.

### i18n keys not fully translated in all locales
**Issue:** `footer.section.*` keys (whatsapp, telegram, texttools, utilities) only exist in `en.ts`. Other locales fall back to English.
**Fix:** Add translations to all 7 locales.
**Status:** Cosmetic — English labels in footer on non-EN pages.

### og:image missing on all pages
**Issue:** No `<meta property="og:image">` on any page. Social sharing shows text-only preview.
**Fix:** Use `astro-og-canvas` or `@vercel/og` to generate 1200×630 PNG per page.
**Status:** Medium priority — affects social media CTR.

### Service Worker precache is hardcoded
**Issue:** `public/sw.js` has a hardcoded list of 177 URLs. Adding a new tool or locale requires manually updating the SW.
**Fix:** Generate precache list at build time via Astro endpoint that reads `Astro.glob`.
**Status:** Low priority — works, just annoying to maintain.

## 🟢 Minor issues

### Phone placeholder is Moscow number on all locales
**Issue:** WhatsApp/Viber/Signal pages show placeholder `7 951 899 4988` (Moscow) on all language variants.
**Fix:** Use locale-specific placeholder (e.g., `55 1234 5678` for ES, `11 91234 5678` for PT).

### `chatLabel = 'Viber'` hardcoded
**Issue:** In ViberContent.astro, `const chatLabel = 'Viber'` is not translated. History button shows "Viber" even on Arabic pages.
**Fix:** Use `t('vb.history.chatBtn')` or just remove the constant.

### `langCodes` uses 3-letter codes (ENG/ESP/POR)
**Issue:** Language switcher shows "ENG" instead of "EN", "ESP" instead of "ES". Non-standard — GitHub/Apple use 2-letter.
**Fix:** Change `langCodes` to 2-letter: `{ en: 'EN', es: 'ES', ... }`.

### `tsconfig.json` not strict
**Issue:** Extends `astro/tsconfigs/base` instead of `astro/tsconfigs/strict`.
**Fix:** Switch to `strict` and fix type errors.
**Status:** Low priority but improves code quality.
