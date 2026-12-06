# aura-shield.app

Marketing site + SEO guides for **Aura: Ad Blocker & Private DNS** (iOS, App Store id 6798394512).
Jekyll on GitHub Pages (no build step; Pages builds on push to `main`). Domain DNS lives in Cloudflare
(zone `aura-shield.app`, records `proxied:true` — TLS is Cloudflare Universal SSL; GitHub never issued its own cert, see Aura `docs/WEB.md`).

- Content rules, allowed claims, page map, query research: [`_notes/BRIEF.md`](_notes/BRIEF.md) — read before writing.
- New guide: `<slug>/index.md` (or `<lang>/<slug>/index.md`) with the front matter from the brief;
  same `ref` across languages = hreflang pair. UI strings per language: `_data/i18n.yml`.
- Local preview: `bundle install && bundle exec jekyll serve` → http://localhost:4000
- Screenshots in `assets/img/<lang>/` are the App Store ones (iTunes lookup `&lang=`), not hand-made.
