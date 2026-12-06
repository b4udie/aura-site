---
layout: guide
lang: en
ref: apps
order: 2
permalink: /block-ads-in-apps-iphone/
title: "How to Block Ads in Apps on iPhone"
description: "How to block ads in iPhone apps, not just Safari: why most ad blockers stop at the browser, what works system-wide, what can't be blocked, and setup."
date: 2026-12-07
faq:
  - q: "Is there an ad blocker that works in all apps on iPhone?"
    a: "Not a Safari content blocker: those only work in Safari. To reach other apps, a blocker has to work at the network level, either as a DNS profile or through a VPN-style connection. A DNS-level blocker like Aura stops ad networks in every app, game and browser, on Wi-Fi and mobile data."
  - q: "Why does my ad blocker only work in Safari?"
    a: "Because most App Store ad blockers are Safari content blockers. iOS gives them a list of rules to apply to web pages in Safari and nothing else. Other apps, including Chrome, games and news apps, never pass through them, so their ads keep loading."
  - q: "Can I block YouTube or Instagram ads on iPhone?"
    a: "Not with a DNS-level blocker, and not with any other blocker that works by refusing ad addresses. YouTube, Instagram, Facebook and TikTok deliver their ads from the same servers as their videos and posts. Blocking those servers would block the app itself. Their own paid plans, where offered, are the reliable way."
  - q: "Will blocking ads in apps make my iPhone slower?"
    a: "A DNS-level blocker doesn't reroute your traffic, so there is no tunnel to slow things down. Blocked ads and trackers are never downloaded at all, so they don't use your data or your connection, and Aura shows an estimate of the mobile data that saves."
---
<div class="answer" markdown="1">
**Short answer:** most iPhone ad blockers only work in Safari. To block ads inside apps, you need a blocker that works at the DNS level, which stops apps from finding ad networks in the first place. It works in games, news apps, shopping apps and other browsers, but can't remove YouTube, Instagram or TikTok ads.
</div>

## Why the ad blocker you installed only works in Safari

If you've searched the App Store for "ad blocker", most results are **Safari content blockers**. Apple designed them for one job: Safari hands them a web page, they hide or block the ads in it, and that's all. They never see what other apps do.

So the same phone can show a clean news site in Safari and a full-screen ad in that news site's own app a minute later. Chrome and other browsers aren't covered either.

## Where ads inside apps come from

Free apps usually don't host their own ads. They include code from an ad network, and that code fetches an ad when it's time to show one. Before fetching anything, the app has to look up where the ad network lives through **DNS**, the phone book apps use to find servers.

Some addresses you will see apps look up all the time:

- `googleads.g.doubleclick.net`: Google's ad network
- `applovin.com`: AppLovin, common in games and utility apps
- `unityads.unity3d.com`: Unity Ads
- `app-measurement.com`: Google's app analytics
- `amplitude.com`: product analytics

The last two aren't ads but trackers: they report what you do inside the app. Many apps include several of these at once.

## What works system-wide

There are two ways to reach every app on an iPhone:

- **DNS-level blocking.** Your iPhone uses a DNS server that refuses to answer for ad and tracker addresses. The app can't connect, so nothing is downloaded. Only the "phone book" changes; your traffic goes where it always went.
- **VPN-based blocking.** Some blockers set up a VPN connection, sometimes one that runs on the phone itself, and filter traffic through it. This also works in apps, but it uses the iPhone's VPN slot, so it often can't run alongside a work VPN.

Aura uses the first approach.

## How to block ads in apps with Aura

Aura saves an encrypted DNS profile (DNS over HTTPS) using Apple's own DNS settings. It is not a VPN: there is no tunnel, no speed loss and no battery drain, and it doesn't occupy the VPN slot, so a work VPN keeps working. It needs iOS 26 or later.

1. Install Aura and tap **Set Up Protection**. The profile is saved automatically.
2. Open **Settings** and tap **General**.
3. Scroll to the last row, **VPN & Device Management**, and tap it.
4. Tap **DNS**, which still says *Automatic*.
5. Choose **Aura**.
6. Return to Aura. The shield checks itself and turns on.

<img class="step" src="/assets/img/en/03_activity.webp" alt="Aura's activity log listing domains apps looked up, with ad and tracker domains marked blocked" width="600" height="1304" loading="lazy">

From then on, Aura blocks ad networks, analytics trackers and known phishing and malware domains in every app, game and browser, on Wi‑Fi and mobile data. The **Activity** log shows a live list of the addresses your apps looked up and whether each was blocked or allowed, so you can see it working rather than take it on trust.

You can tune what gets blocked with Aura's filters: **Ads & Trackers** and **Malware & Phishing** (each Standard or Strict), plus **Social Trackers** and **Safe Search**. The lists behind them are public community lists such as the AdGuard DNS filter, OISD, AdAway, Phishing Army and URLhaus.

There is no account to create, and Aura doesn't keep your browsing history. It's a free download with a 3-day free trial, then a weekly or annual subscription.

## Honest limits

- **YouTube, Instagram, Facebook and TikTok ads can't be blocked** by Aura or any other DNS blocker. These services deliver ads from the same servers as their videos and posts. Blocking those servers would block the app.
- **Empty spaces on web pages stay.** A DNS blocker stops the ad from loading but can't tidy the page around it. Hiding empty ad boxes is what Safari content blockers do, so using both together is fine.
- **Ads an app serves itself** from its own servers look the same as the app's content and can't be separated from it.
- **Some apps rely on ads or trackers to work.** It's rare, but if an app misbehaves, use the one-tap **pause** in Aura, then turn it back on. The Strict levels block more, which also means more chance of something breaking.
- **Another VPN or DNS app can take over.** If one is active, its DNS settings can take precedence over Aura's.
- **It doesn't hide your IP address.** Blocking ads isn't anonymity.

## Alternatives

- **A Safari content blocker** such as 1Blocker or AdGuard for Safari is excellent inside Safari, including cleaning up page layout. It doesn't work in apps, which is why many people pair one with a DNS blocker.
- **Paying for the app's ad-free version** is the most reliable way to remove ads from an app you use daily, and it supports the developer.
- **A public DNS profile** from AdGuard DNS or NextDNS, installed by hand, blocks at the same level as Aura. Setup takes more steps, and AdGuard DNS's free profile has no per-app log.
- **Screen Time** doesn't block ads. It limits time and content, not advertising.

If games are your main problem, see [how to block ads in games on iPhone](/block-ads-in-games-iphone/), which covers rewarded ads and other game-specific quirks. If you care more about what apps report about you than about the ads, read [how to block trackers on iPhone](/block-trackers-iphone/).
