---
layout: guide
lang: en
ref: pihole
order: 6
permalink: /pihole-on-iphone/
title: "Pi-hole on iPhone: Away From Home, and Easier Options"
description: "Pi-hole on iPhone explained: how to point your iPhone at it at home, why it stops working on mobile data, and simpler DNS ad blocker options for iPhone."
date: 2026-12-07
faq:
  - q: "Does Pi-hole work on iPhone?"
    a: "Yes, on your home Wi-Fi. If your router hands out the Pi-hole as its DNS server, your iPhone uses it automatically. You can also set it for one network in the Wi-Fi settings under Configure DNS. On mobile data or any other Wi-Fi, the iPhone stops using it unless you connect back home through a VPN."
  - q: "Can I use Pi-hole on mobile data on iPhone?"
    a: "Not directly. iPhone has no setting to type a DNS server for mobile data, and your Pi-hole sits on your home network. The usual workaround is a VPN back to your home, for example with WireGuard or Tailscale, so lookups travel home and through the Pi-hole. That takes setup and uses the iPhone's VPN slot."
  - q: "What is the easiest DNS ad blocker for iPhone?"
    a: "One that comes as a DNS profile, because it works on Wi-Fi and mobile data without a home server. You can install a profile from a provider such as AdGuard DNS or NextDNS, or use an app such as Aura that saves the profile for you. Either way, you select it in Settings, General, VPN & Device Management, DNS."
  - q: "Is Pi-hole better than a DNS profile?"
    a: "It depends on what you want. Pi-hole gives you full control and covers every device at home, including TVs and consoles, at the cost of running and maintaining a small server. A DNS profile covers one iPhone wherever it is, with no hardware. Many people with a Pi-hole at home still use a profile on their phone."
---
<div class="answer" markdown="1">
**Short answer:** Pi-hole works on iPhone only on your home Wi‑Fi, unless you build a VPN back to your home network. Away from home, your iPhone uses other DNS servers and ads return. For blocking everywhere, an encrypted DNS profile is simpler: it works on any Wi‑Fi and on mobile data, with no server.
</div>

## What Pi-hole is

**Pi-hole** is free, open-source software that blocks ads and trackers for a whole home network. You install it on a small always-on computer, often a Raspberry Pi, and tell your router to use it as the network's **DNS server**. DNS is the phone book apps use to find servers: before any app loads an ad, it asks where the ad server is. Pi-hole answers "nowhere" for ad and tracker addresses on its blocklists, so the ad never loads.

Because it works at the network level, Pi-hole covers every device in the house: phones, tablets, laptops, smart TVs and consoles, without installing anything on them. It also has a dashboard where you can see what each device looked up and what was blocked. That's why it's popular with technical users.

## Using Pi-hole on iPhone at home

If your router already gives out the Pi-hole as its DNS server, your iPhone uses it automatically on your home Wi‑Fi. There's nothing to do.

If you can't change the router, you can point your iPhone at it for one network:

1. Open **Settings → Wi‑Fi** and tap the info button next to your home network.
2. Tap **Configure DNS** and choose **Manual**.
3. Remove the existing servers and add your Pi-hole's local IP address.
4. Tap **Save**.

This only applies to that one Wi‑Fi network.

## Why Pi-hole stops working when you leave the house

This is where most people get stuck. As soon as your iPhone switches to mobile data, or joins a café or office network, it uses that network's DNS server instead. Your Pi-hole is still at home, doing nothing for your phone, and ads come back.

There are three reasons it's hard to fix:

- **iPhone has no manual DNS setting for mobile data.** The Configure DNS option exists only for individual Wi‑Fi networks.
- **The Pi-hole lives on your home network.** To reach it from outside, your phone needs a private path back home.
- **Exposing it to the internet is a bad idea.** A DNS server open to the whole internet can be found and abused by strangers, which the Pi-hole project itself warns against.

The usual answer is a **VPN back to your home**: you run something like WireGuard or Tailscale, connect your iPhone to it, and route DNS lookups through the tunnel to your Pi-hole. It works, but it means more software to set up and keep updated, your home internet and server must stay online, and the VPN occupies the iPhone's VPN slot, so it can clash with a work VPN.

## DNS-profile alternatives that work everywhere

iPhones can use an **encrypted DNS profile**: a setting that sends your lookups to a DNS server of your choice over an encrypted connection, on any Wi‑Fi and on mobile data. A profile that blocks ads does the same job as Pi-hole for your phone, without a home server.

| | Pi-hole at home | Pi-hole + home VPN | Public DNS profile (AdGuard DNS, NextDNS) | Aura |
|---|---|---|---|---|
| Works away from home | No | Yes | Yes | Yes |
| Needs your own hardware | Yes | Yes | No | No |
| Uses the VPN slot | No | Yes | No | No |
| Covers other home devices | Yes | Yes | Only if set up on each | No, this iPhone |
| Lookups encrypted on other networks | No | Inside the VPN | Yes | Yes |

**Public DNS profiles.** AdGuard DNS and NextDNS both offer profiles you can download in Safari and install. NextDNS lets you pick blocklists and view logs from its website. AdGuard DNS has a free public profile that blocks ads with a ready-made list, without a per-app log. Both need a few manual steps: download, install the profile, then select it under **Settings → General → VPN & Device Management → DNS**.

### Setting up Aura instead

Aura is an iPhone app that saves an encrypted DNS profile (DNS over HTTPS) for you using Apple's DNS settings. It is not a VPN, so it doesn't use the VPN slot or reroute your traffic.

1. Install Aura (iOS 26 or later) and tap **Set Up Protection**. The profile is saved automatically.
2. Open **Settings → General**, scroll to the last row, **VPN & Device Management**, and tap it.
3. Tap **DNS** (it says *Automatic*) and choose **Aura**.
4. Return to Aura. The shield checks itself.

<img class="step" src="/assets/img/en/03_activity.webp" alt="Aura's activity log showing blocked and allowed lookups, similar to a Pi-hole query log" width="600" height="1304" loading="lazy">

If you like Pi-hole's query log, Aura's **Activity** log will feel familiar: a live list of the domains your apps looked up and whether each was blocked or allowed. Its filters (**Ads & Trackers** and **Malware & Phishing**, each Standard or Strict, plus **Social Trackers** and **Safe Search**) use public community lists you may already know from Pi-hole: the AdGuard DNS filter, OISD, AdAway, Phishing Army and URLhaus. You can pause it with one tap, there's no account, and it doesn't keep your browsing history. It's free to download with a 3-day free trial, then a weekly or annual subscription.

## Honest limits, whichever you choose

- **YouTube, Instagram, Facebook and TikTok ads can't be blocked** by Pi-hole, Aura or any DNS blocker, because they come from the same servers as the content.
- **DNS blocking doesn't hide your IP address.** It changes who answers your lookups, nothing more.
- **Only one DNS setting wins on the iPhone.** If a VPN or another DNS app is active, its DNS settings can take precedence. That includes a Pi-hole VPN and a DNS profile at the same time: pick one.
- **Aura covers this iPhone only,** not your TV or laptop. If you want the whole house covered, Pi-hole is still a good tool for home, and a profile can cover the phone when you're out.

For a plain-language explanation of encrypted DNS on iPhone, read [how to set up private DNS on iPhone](/private-dns-iphone/). If ads inside apps are your main reason for looking at Pi-hole, see [how to block ads in apps on iPhone](/block-ads-in-apps-iphone/).
