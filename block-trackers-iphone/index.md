---
layout: guide
lang: en
ref: trackers
order: 4
permalink: /block-trackers-iphone/
title: "How to Block Trackers on iPhone"
description: "How to block trackers on iPhone: what Ask App Not to Track does and doesn't stop, free iOS settings to turn on, and how to block tracker domains in apps."
date: 2026-12-07
faq:
  - q: "Does Ask App Not to Track block all tracking?"
    a: "No. It stops an app from reading your advertising identifier and tells the developer not to track you across other companies' apps and websites. It doesn't stop the app from sending analytics about how you use it, and it can't check whether every company respects the request. Blocking tracker domains stops those reports from being sent."
  - q: "How can I see which trackers my apps contact?"
    a: "Turn on App Privacy Report in Settings, Privacy and Security. It lists the domains each app contacted over the last seven days. A DNS-level blocker like Aura goes a step further: its activity log shows the domains apps look up as it happens and marks the tracker ones as blocked."
  - q: "Will blocking trackers break my apps?"
    a: "Usually not. Analytics and advertising trackers aren't needed for an app to work, so most apps carry on as normal. Occasionally an app depends on one of these services. If something stops working, pause the blocker for a moment, or lower a filter from Strict to Standard."
  - q: "Do trackers on iPhone see my location?"
    a: "Only if an app has location permission and chooses to share it. You can check and change this in Settings, Privacy and Security, Location Services. Blocking tracker domains helps here too, because a report that is never sent can't carry anything, location included."
---
<div class="answer" markdown="1">
**Short answer:** turn off **Allow Apps to Request to Track** in **Settings → Privacy & Security → Tracking**, and switch on Safari's tracking protection. That limits tracking, but apps can still send analytics. To stop those reports, block tracker domains with a DNS-level blocker, which works in every app.
</div>

## What "tracking" means on an iPhone

Most apps include small pieces of code from other companies: analytics services that record which screens you open and how long you stay, advertising networks that build a profile to choose ads, and fingerprinting services that try to recognise your device. Each of them sends reports to its own servers, often several times a minute while you use the app.

Some real tracker domains you'll see apps contact:

- `app-measurement.com`: Google's app analytics (Firebase)
- `amplitude.com`: product analytics
- `fingerprintjs.io`: device fingerprinting
- `googleads.g.doubleclick.net`: Google's ad network, which also measures you for ads

You don't see any of this happening. There's no icon and no prompt.

## What Apple's built-in settings do

Apple has added useful privacy settings over the years, and they're free. Turn these on first.

1. **Stop tracking requests.** Open **Settings → Privacy & Security → Tracking** and turn off **Allow Apps to Request to Track**. Apps then can't read your device's advertising identifier, and they're asked not to track you across other companies' apps and websites.
2. **Protect Safari.** Open **Settings → Apps → Safari** and make sure **Prevent Cross-Site Tracking** is on. This limits how websites follow you from one site to another in Safari.
3. **See who apps talk to.** In **Settings → Privacy & Security**, scroll down to **App Privacy Report** and turn it on. After a few days, it lists the domains each app contacted. Many people are surprised by how long the list is.
4. **Review permissions.** In **Settings → Privacy & Security**, check **Location Services**, **Contacts** and **Photos**, and remove access from apps that don't need it.

### Where these settings stop

"Ask App Not to Track" is a request plus a lock on one identifier. It doesn't stop an app from sending analytics about what you do inside it, and it can't check whether a company honours the request. App Privacy Report shows you the traffic but doesn't block it. Safari's protection only covers Safari.

To actually stop the reports from leaving your phone, you need to block the tracker domains themselves.

## How to block tracker domains in every app

Before an app can send a report, it has to look up the tracker's server through **DNS**, the phone book apps use to find servers. A DNS-level blocker refuses to give an address for known tracker domains, so the report is never sent. Because this happens for the whole iPhone, it covers every app, game and browser, on Wi‑Fi and mobile data.

Aura is an app that does this. It saves an encrypted DNS profile using Apple's DNS settings; it is not a VPN, so nothing is rerouted, and it doesn't use the VPN slot. It needs iOS 26 or later.

1. Install Aura and tap **Set Up Protection**. The profile is saved automatically.
2. Open **Settings → General**, scroll to the last row, **VPN & Device Management**, and tap it.
3. Tap **DNS** (it says *Automatic*) and choose **Aura**.
4. Return to Aura. The shield checks itself.
5. In Aura's filters, keep **Ads & Trackers** on. Choose **Strict** if you want more tracker domains blocked, and turn on **Social Trackers** to also block social networks' tracking domains.
6. Use your apps as normal for a while, then open the **Activity** log to see which domains they looked up and which were blocked.

<img class="step" src="/assets/img/en/07_blocked.webp" alt="Aura showing tracker and ad domains blocked across apps" width="600" height="1304" loading="lazy">

The lists behind Aura's filters are public community lists, such as the AdGuard DNS filter, OISD and AdAway, so what counts as a tracker isn't a secret. Aura has no account and doesn't keep your browsing history. It's free to download with a 3-day free trial, then a weekly or annual subscription.

## Honest limits

- **Tracking that runs through an app's own servers can't be blocked.** If an app sends analytics to the same servers it uses for its content, blocking them would break the app. Inside Facebook, Instagram or TikTok, for example, what you do is recorded by the service itself.
- **Your IP address isn't hidden.** The sites and apps you use still see it. Blocking trackers reduces the data collected, but it isn't anonymity.
- **Accounts still identify you.** If you're signed in to a service, it knows what you do there, whatever you block.
- **More blocking means more chance of breakage.** The Strict levels and Social Trackers catch more, and occasionally an app feature relies on something they block. If that happens, pause Aura with one tap or turn the option back down.
- **Another VPN or DNS app can take over.** If one is active, its DNS settings can take precedence.

## Alternatives

- **Apple's settings above** are free and worth turning on whatever else you do.
- **Safari content blockers** such as 1Blocker or AdGuard for Safari block trackers well on web pages, but they don't work in apps.
- **A public DNS profile** from AdGuard DNS or NextDNS also blocks tracker domains at the DNS level. You install it by hand; AdGuard DNS's free profile doesn't show a per-app log.
- **Deleting apps you rarely use** is the simplest way to stop their trackers.

Tracker and ad blocking usually come together; for the ad side, see [how to block ads in apps on iPhone](/block-ads-in-apps-iphone/). To understand the encrypted DNS part, read [how to set up private DNS on iPhone](/private-dns-iphone/).
