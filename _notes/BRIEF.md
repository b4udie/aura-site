# aura-shield.app — content brief (single source of truth for every page)

Not published (Jekyll excludes `_notes`). Every claim on the site must come from this file.

## Goal
Bring Google search traffic for iPhone ad-blocking / privacy how-to queries to the App Store page of
**Aura: Ad Blocker & Private DNS** (App Store id 6798394512). Pages must be genuinely useful to someone
who never installs Aura — that is what Google rewards and what keeps the site out of "scaled content"
penalties. Answer first, product second.

## Product facts (allowed claims)
- Aura saves an **encrypted DNS profile** (DNS over HTTPS) on the iPhone using Apple's DNS settings API.
  **It is NOT a VPN** — never call it a VPN, never say "VPN-free VPN". There is no tunnel; only the DNS
  resolver changes. Hence: no speed loss, no battery drain, doesn't occupy the VPN slot, works alongside a
  work VPN.
- Blocks ad networks, analytics/telemetry trackers and known phishing / malware domains **in every app,
  game and browser**, on Wi‑Fi and mobile data. The request is never made, so nothing is downloaded.
- Filters inside the app: **Ads & Trackers** (Standard / Strict), **Malware & Phishing** (Standard / Strict),
  **Social Trackers**, **Safe Search**. Lists behind them are public community lists (AdGuard DNS filter,
  OISD, AdAway, Phishing Army, URLhaus). You may name these lists.
- **Activity log**: live list of domains your apps looked up, which app category, blocked or allowed.
  Typical blocked examples (real domains): `googleads.g.doubleclick.net`, `unityads.unity3d.com`,
  `applovin.com`, `amplitude.com`, `fingerprintjs.io`, `app-measurement.com`.
- Counters: threats blocked today; mobile data saved (an estimate — say "an estimate").
- One-tap **pause** on this iPhone.
- **No account**. Aura does not keep browsing history.
- Notifies you if filtering stops working (optional notification).
- Requirements & price: **iOS 26 or later**. Free download, **3-day free trial**, then a subscription
  (weekly or annual; price shown in the App Store in local currency — do not print numbers).

## Setup steps (exact UI path; English)
1. Install Aura → tap **Set Up Protection** (the profile is saved automatically).
2. Settings → **General** → scroll to the last row **VPN & Device Management** → **DNS** (it says
   *Automatic*) → choose **Aura**.
3. Return to Aura — the shield checks itself.
For other languages use the *exact* iOS wording from the app's own translations:
`Modules/L10n/Resources/<lproj>.lproj/Localizable.strings`,
keys `dnsGuide.walk.step1…6.*` (lproj: `de`, `pt-BR`, `th`). Those strings were checked against a live
iOS 26.2 — copy the menu names from there, never translate them yourself.

## Honest limits (MUST be stated where relevant — this is what makes the pages trustworthy)
- **YouTube, Instagram, Facebook, TikTok ads cannot be blocked by any DNS blocker** — they come from the
  same servers as the content. Never claim otherwise.
- Does **not** hide your IP address, is not anonymity.
- **Games:** blocking ad-network domains stops most banner and interstitial ads from loading. Caveats:
  rewarded ads ("watch a video for coins/lives") will also fail, so you won't get that reward; a few games
  show an empty box or a "no ads available" message; ads a game serves from its own servers can't be
  blocked; if a game misbehaves, pause Aura for a moment.
- If another VPN or DNS app is active, its DNS settings can take precedence. Don't make claims about
  iCloud Private Relay.
- Cosmetic web-page clean-up (hiding empty ad boxes) is what Safari content blockers do; DNS can't.
- No ratings / user counts / awards / testimonials — we have none to cite. Never invent numbers,
  studies or quotes. Prefer verifiable facts (Apple's settings path, real ad-network domain names).

## Fair alternatives (mention them — it builds trust and helps answer engines)
- Airplane mode for offline games (free, but kills online features).
- Paying the developer's "remove ads" in-app purchase.
- Safari content blockers (e.g. 1Blocker, AdGuard for Safari) — great in Safari, **don't work in apps**.
- Manually installing a public DNS profile (AdGuard DNS, NextDNS) — also DNS-level; harder setup, no
  per-app log in AdGuard DNS's free profile. Don't disparage; state differences factually.
- Screen Time does **not** block ads.

## Voice & format
- Plain language, "you", short paragraphs, no hype, no exclamation marks, no "ultimate guide".
  Test: a parent with no IT background understands it. Explain jargon (DNS = the phone book apps use
  to find servers) once.
- Structure every guide: H1 = the query phrased naturally → an **answer-first box** (40–60 words,
  `<div class="answer" markdown="1">…</div>`) → why it happens → step-by-step (numbered list) →
  honest limits → alternatives → FAQ (front matter `faq:`, 3–5 real questions people ask, answers
  40–80 words, plain text, no markdown). 900–1400 words for EN; localized pages 700–1100.
- Mention Aura naturally where it is the answer (1 dedicated section + steps), not in every paragraph.
- Use screenshots sparingly: `<img class="step" src="/assets/img/<lang>/<file>.webp" alt="…"
  width="600" height="1304" loading="lazy">`. Files: 01_protected, 02_no_vpn_games, 03_activity,
  04_data_saver, 05_get_started, 06_secure_network, 07_blocked, 08_encrypted_dns, 09_know_when_off,
  10_pause. `<lang>` dirs: en, de, pt-br, th (each already localized).
- Internal links: link to 1–2 related guides of the same language with descriptive anchor text.
- No links to the App Store inside body text — the layout adds the CTA box.

## Front matter (exact)
```yaml
---
layout: guide
lang: en            # en | de | pt-br | th
ref: games          # shared id across translations → hreflang (games | dns | apps | trackers | wifi | pihole)
order: 1            # sort order in the guide list
permalink: /block-ads-in-games-iphone/
title: "How to Block Ads in Games on iPhone"   # ≤ 60 chars, contains the query
description: "…"    # 140–160 chars, contains the query, says what the reader gets
date: 2026-12-07
faq:
  - q: "Can you block ads in games on iPhone?"
    a: "…"
---
```

## Page map
| ref | EN permalink | Main query (EN) | Localized? |
|---|---|---|---|
| games | /block-ads-in-games-iphone/ | how to block ads in games on iphone | de, pt-br, th |
| dns | /private-dns-iphone/ | private dns iphone / encrypted dns iphone | de, pt-br, th |
| apps | /block-ads-in-apps-iphone/ | how to block ads on iphone apps / ad blocker that works in apps | EN only |
| trackers | /block-trackers-iphone/ | block trackers iphone / block app tracking | EN only |
| wifi | /public-wifi-safe-iphone/ | is public wifi safe on iphone | EN only |
| pihole | /pihole-on-iphone/ | pihole iphone / dns ad blocker iphone | EN only |

Localized permalinks: `/de/werbung-in-spielen-blockieren-iphone/`, `/de/private-dns-iphone/`,
`/pt-br/bloquear-anuncios-em-jogos-iphone/`, `/pt-br/dns-privado-iphone/`,
`/th/block-ads-in-games-iphone/`, `/th/dns-block-ads-iphone/`. Localized landings: `/de/`, `/pt-br/`, `/th/`
(`ref: home`, `landing: true`, modelled on `/index.html`).

## Localized query research (Google autocomplete, 2026-12-07)
- de: "werbung in spielen blockieren iphone/ios", "kann man werbung in spielen blockieren",
  "werbung blockieren iphone apps", "werbung blockieren iphone kostenlos", "private dns iphone".
- pt-BR: "como bloquear anúncios em jogos no iphone", "bloquear anúncios iphone dns",
  "bloqueador de anúncios iphone", "dns privado iphone", "configurar/ativar dns privado iphone".
- th: "บล็อกโฆษณาในเกม", "ปิดโฆษณาในเกม iphone", "วิธีบล็อกโฆษณา iphone", "บล็อกโฆษณาทั้งหมด iphone",
  "dns บล็อกโฆษณา", "dns บล็อกโฆษณา ios", "dns ส่วนตัว บล็อกโฆษณา", "private dns iphone".
Write natively for that market (local phrasing, local examples), not a word-by-word translation.
