---
layout: guide
lang: en
ref: games
order: 1
permalink: /block-ads-in-games-iphone/
title: "How to Block Ads in Games on iPhone"
description: "How to block ads in games on iPhone: why Safari blockers can't help, how DNS-level blocking stops game ad networks, the caveats, and free options."
date: 2026-12-07
faq:
  - q: "Can you block ads in games on iPhone?"
    a: "Yes, for most games. Ads in mobile games are usually loaded from a handful of ad networks such as Unity Ads, AppLovin, Google AdMob and ironSource. A DNS-level blocker refuses to look up those networks, so banner and full-screen ads often fail to load. Ads a game serves from its own servers can't be blocked this way."
  - q: "Will blocking ads stop me getting rewards for watching videos?"
    a: "Yes. Rewarded ads, the ones that give you coins, lives or a second chance for watching a video, come from the same ad networks as every other ad. When those networks are blocked, the video can't load, so the game can't give you the reward. Pause the blocker for a moment if you want one."
  - q: "Does Screen Time block ads in games?"
    a: "No. Screen Time can limit how long a game is used, restrict purchases and filter adult websites, but it has no setting that stops ads inside apps or games. To remove ads you need either the game's own paid ad-free option, airplane mode for offline games, or a DNS-level blocker."
  - q: "Does airplane mode remove ads from games?"
    a: "For games that work offline, usually yes, because the game can't reach any ad network without a connection. The downside is that everything online stops too: multiplayer, cloud saves, leaderboards, daily rewards and messages. Some games refuse to start without a connection at all."
  - q: "Is it allowed to block ads in games?"
    a: "Changing which DNS server your own iPhone uses is a normal iOS setting, and blocking ads on your own device is a personal choice. Keep in mind that free games earn money from ads. If you enjoy a game and play it often, buying its remove-ads option supports the developer directly."
---
<div class="answer" markdown="1">
**Short answer:** yes, you can block most ads in games on iPhone. Safari ad blockers don't work inside games, but a DNS-level blocker does: it stops your iPhone from finding the ad networks games load ads from, such as Unity Ads, AppLovin and Google AdMob. Rewarded "watch a video" ads stop working too.
</div>

## Why games show so many ads

Most free games make their money from ads. The game developer doesn't usually sell those ads itself. Instead, the game includes a small piece of code from an ad network, and every time there is a break in play, that code asks the network for an ad to show.

To do that, the game first has to find the ad network's server on the internet. It does this through **DNS**, which works like the phone book apps use to find servers: the game asks "where is `unityads.unity3d.com`?" and gets back an address to connect to. Only then is the ad downloaded and shown.

These are some of the ad networks you will find in many iPhone games, with real addresses games look up:

- **Google AdMob**: `googleads.g.doubleclick.net`, `pagead2.googlesyndication.com`
- **Unity Ads**: `unityads.unity3d.com`
- **AppLovin**: `applovin.com` and its subdomains
- **ironSource** (now part of Unity): addresses under `supersonicads.com`

A single game often uses several networks at once, so that if one has no ad ready, another fills the gap.

### Why the usual ad blockers don't help

If you have tried an ad blocker from the App Store before, it was probably a **Safari content blocker**. Those only work inside Safari. iOS doesn't let them see what other apps do, so a game never passes through them.

## How DNS blocking stops game ads

A DNS-level blocker replaces the "phone book" your iPhone uses. When a game asks for an ad network's address, the blocker simply doesn't give one. The game can't connect, so the ad is never downloaded. Everything else, the game itself, your progress, multiplayer, still gets a normal answer.

Because this happens at the level of the whole iPhone, it works in every game and app, on Wi‑Fi and on mobile data. A side effect is that blocked ads don't use your data allowance, since they are never downloaded.

## How to block ads in games on iPhone with Aura

Aura is an app that sets up this kind of DNS blocking for you. It saves an encrypted DNS profile using Apple's own DNS settings. It is not a VPN: there is no tunnel, your traffic isn't rerouted, so games don't slow down and it doesn't take the place of a work VPN.

1. Install Aura (it needs iOS 26 or later) and tap **Set Up Protection**. The DNS profile is saved to your iPhone automatically.
2. Open the **Settings** app and tap **General**.
3. Scroll to the very last row, **VPN & Device Management**, and tap it.
4. Tap **DNS**. It still says *Automatic*.
5. Choose **Aura**. That one tap turns it on.
6. Go back to Aura. The shield checks itself and shows that protection is on.
7. Play a game for a minute, then open Aura's **Activity** tab: you will see the addresses your iPhone looked up while you played, with ad networks marked as blocked.

<img class="step" src="/assets/img/en/02_no_vpn_games.webp" alt="Aura blocking ad network requests from games, including Unity Ads and AppLovin" width="600" height="1304" loading="lazy">

Aura's **Ads & Trackers** filter has two levels, Standard and Strict. If ads still appear in a game, try **Strict**, which blocks more. Aura's lists come from public community projects such as the AdGuard DNS filter, OISD and AdAway.

Aura is free to download and starts with a 3-day free trial, then a weekly or annual subscription.

## Honest limits

Blocking ad networks works well for most games, but not perfectly. Here is what to expect:

- **Rewarded ads stop working.** If a game offers coins, lives or a second chance for watching a video, that video comes from the same blocked networks. It won't load, so you won't get the reward. Some players pause the blocker for a moment when they want one.
- **Empty boxes or "no ads available".** A few games show a blank space where the banner used to be, or a message that no ad could be loaded. That is the game reacting to the blocked network, and it's harmless.
- **Ads from the game's own servers can't be blocked.** Promotions a game loads from its own servers, such as offers for its in-game shop, come from the same place as the game itself, so a DNS blocker can't remove them without breaking the game.
- **A game may misbehave.** Rarely, a game waits for an ad before letting you continue. If that happens, tap **pause** in Aura, finish the moment, and turn it back on.
- **Another VPN or DNS app can take over.** If you run a VPN or another DNS app at the same time, its DNS settings can take precedence.

For ads inside other apps, see [how to block ads in apps on iPhone](/block-ads-in-apps-iphone/).

## Other ways to stop ads in games

DNS blocking isn't the only option. Depending on the game and how much you play, one of these may suit you better:

- **Pay for "remove ads".** Many games sell a one-time in-app purchase that removes forced ads. It is the most reliable option for a game you play every day, and it pays the people who made it. Rewarded ads often stay available, because you choose to watch them.
- **Airplane mode.** For games that work offline, turning on airplane mode stops all ads, for free. The catch is that online features stop too: multiplayer, cloud saves, daily rewards. Some games won't start offline.
- **Install a public DNS profile yourself.** Services such as AdGuard DNS and NextDNS offer DNS profiles you can install by hand. They block at the same level as Aura. Setup takes more steps, and AdGuard DNS's free profile doesn't show you a log of what was blocked. Our [private DNS guide](/private-dns-iphone/) explains how DNS profiles work.
- **Look for games without ads.** Apple Arcade games and many paid games have no third-party ads at all.

What doesn't work: Safari content blockers (they don't run inside games) and Screen Time (it has no ad setting).
