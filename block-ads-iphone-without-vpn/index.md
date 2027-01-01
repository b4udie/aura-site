---
layout: guide
lang: en
ref: without-vpn
order: 9
permalink: /block-ads-iphone-without-vpn/
title: "How to Block Ads on iPhone Without a VPN"
description: "How to block ads on iPhone without a VPN: free Safari options, a DNS profile that works in every app, setup steps for iOS 26 and 27, and honest limits."
date: 2027-01-01
faq:
  - q: "Can you block ads on iPhone without a VPN?"
    a: "Yes, in two ways. A Safari content blocker filters web pages inside Safari. An encrypted DNS profile works across the whole phone by refusing to look up ad servers, so it also covers apps, games and other browsers. Neither one sends your traffic through a VPN tunnel, and you can use both at the same time."
  - q: "Why do so many iPhone ad blockers ask to add a VPN?"
    a: "Because iOS doesn't let one app reach inside another to remove ads. Some blockers get around this by setting up a VPN connection, sometimes one that runs only on the phone, and filtering what passes through it. A DNS profile is another way to cover all apps, and it uses Apple's own DNS settings instead of a VPN connection."
  - q: "Can I use a DNS ad blocker together with my work VPN?"
    a: "Yes. A DNS profile doesn't occupy the VPN slot, so you don't have to remove either one. While the VPN is connected, though, its own DNS settings can take precedence, and you may see ads again until you disconnect. If your employer manages the phone, ask before changing its network settings."
  - q: "Is there a free way to block ads on iPhone without a VPN?"
    a: "Yes. Some Safari content blockers are free, and some public DNS providers offer a free profile that blocks ads, which you install yourself. Safari's Hide Distracting Items is built in, but Apple says it doesn't permanently hide ads that update often. Airplane mode also stops most ads in games that work offline."
  - q: "Does blocking ads without a VPN hide my IP address?"
    a: "No. A DNS profile encrypts the lookups your iPhone makes and can refuse the ones for ad servers, but your traffic still goes straight to the sites and apps you use, and they see your IP address. A Safari content blocker doesn't hide it either. If hiding your IP address is the goal, an ad blocker is the wrong tool."
---
<div class="answer" markdown="1">
**Short answer:** to block ads on iPhone without a VPN, use a Safari content blocker for web pages, or an encrypted DNS profile for every app, game and browser. Choose the profile in **Settings → General → VPN & Device Management → DNS**. Neither removes ads inside the YouTube, Instagram, Facebook or TikTok apps.
</div>

## Why so many ad blockers want a VPN

On an iPhone, one app can't reach inside another to remove its ads. To cover the whole phone, a blocker has to work with the network connection that all apps share.

One way is to set up a VPN connection and filter what passes through it. Sometimes that connection runs only on the phone, and sometimes it leads to a company's server. Either way, iOS treats it as a VPN, which can get in the way if you already use one for work.

The other way is **DNS**, the phone book apps use to find servers. Before an app can show an ad, it usually has to look up an ad server such as `googleads.g.doubleclick.net` or `applovin.com`. If the lookup is refused, the ad is never downloaded. Only the phone book changes. The rest of your traffic goes where it always went.

## The three approaches compared

| | Safari content blocker | VPN-based blocker | DNS profile |
|---|---|---|---|
| Works in Safari | Yes | Yes | Yes |
| Works in apps, games and other browsers | No | Yes | Yes |
| Uses the iPhone's VPN slot | No | Yes | No |
| Can be used with a work VPN | Yes | Often not | Yes, but the VPN's DNS may take over while it's connected |
| Hides empty ad boxes on web pages | Yes | Depends on the blocker | No |
| Ads in the YouTube, Instagram, Facebook and TikTok apps | No | Not if it filters by address | No |

**Which should you pick?** If ads only bother you on websites and you use Safari, start with a content blocker. If they bother you in games and apps and you don't want a VPN, use a DNS profile. Using both is fine, because they do different jobs.

## Option 1: a Safari content blocker

This is the simplest choice for web pages. Apple describes the same path in its user guides for [iOS 26](https://support.apple.com/guide/iphone/get-extensions-iphab0432bf6/26/ios/26) and [the current version](https://support.apple.com/guide/iphone/get-extensions-iphab0432bf6/ios), so these steps apply to iOS 26 and iOS 27:

1. Install a content blocker from the App Store.
2. Open **Settings**, tap **Apps**, then **Safari**.
3. Tap **Extensions**, then tap the blocker you installed.
4. Turn on **Allow Extension**. If the blocker lists several parts, turn on each one.
5. Reload the page in Safari.

For a single annoying item on a page, Safari has a built-in tool called [Hide Distracting Items](https://support.apple.com/en-us/120682). Apple says it doesn't permanently hide ads or other things that update often, so it isn't a real ad blocker.

## Option 2: a DNS profile that works in every app

A DNS profile tells your iPhone to send its lookups, encrypted, to a DNS server you chose. If that server refuses ad and tracker addresses, ads from those networks stop loading on both Wi‑Fi and mobile data.

You can get a profile in two ways: download one from a public DNS provider's website and install it by hand, or let an app save it for you.

### Setting it up with Aura

Aura is an ad and tracker blocker that saves an encrypted DNS profile to your iPhone. **It is not a VPN.** There is no tunnel, so it doesn't slow your connection or drain your battery. It works in every app and browser, not just Safari. There is no account to create, and it doesn't keep your browsing history. It needs iOS 26 or later.

1. Install Aura and tap **Set Up Protection**. The profile is saved automatically.
2. Open **Settings** and tap **General**.
3. Scroll to the last row, **VPN & Device Management**, and tap it. The name mentions VPN, but that's only where Apple keeps this setting.
4. Tap **DNS**, which says *Automatic*.
5. Choose **Aura**.
6. Return to Aura. The shield checks itself and shows whether protection is working.

<img class="step" src="/assets/img/en/02_no_vpn_games.webp" alt="Aura's Activity log showing ad and tracker addresses from apps and games marked as blocked" width="600" height="1304" loading="lazy">

Aura is a free download with a 3-day free trial, then a weekly or annual subscription.

### Installing a public DNS profile by hand

1. In Safari, download the profile from the DNS provider's own website. Check that it says it blocks ads, because many public DNS services don't.
2. Open **Settings**, tap the downloaded profile near the top, then tap **Install** and follow the prompts.
3. Go to **Settings → General → VPN & Device Management → DNS** and choose that provider.

### Is the path the same on iOS 26 and iOS 27?

We checked the DNS steps on iOS 26. For iOS 27, Apple's current guide still places profiles under [Settings → General → VPN & Device Management](https://support.apple.com/guide/iphone/install-or-remove-configuration-profiles-iph6c493b19/ios), but that page doesn't mention the **DNS** row in either version. So treat that last tap as unconfirmed by Apple on iOS 27.

iOS 27 also has **Connectivity Assist**, which uses mobile data when Wi‑Fi is weak. If ads come back after you update, see [why an ad blocker stops working on iPhone](/ad-blocker-not-working-iphone/).

## How to check that it works

1. If you have a VPN, disconnect it for the test, unless your employer requires it.
2. Close an app or game that usually shows banner ads, then open it again.
3. Go to **VPN & Device Management → DNS** and make sure your profile is selected, not *Automatic*.

In Aura, you can also open the **Activity** log. It lists the addresses your apps looked up and shows which were blocked.

To stop using a DNS profile, go back to the same screen and choose **Automatic**.

## What you can't block this way

- **YouTube, Instagram, Facebook and TikTok ads.** They come from the same servers as the videos and posts, so a DNS blocker can't separate them. That includes Aura.
- **Ads an app serves from its own servers.** To DNS, they look the same as the app's content.
- **Empty boxes on web pages.** DNS stops the ad from loading but can't tidy up the space it leaves. A Safari content blocker can.
- **Your IP address stays visible.** Blocking ads isn't anonymity.

There is one side effect in games: "watch a video for a reward" ads may stop loading too, so you won't get the reward. In Aura, you can pause protection with one tap and turn it back on afterwards.

## When you don't need a blocker at all

- **One app bothers you.** If it sells a "remove ads" upgrade, that's often the most dependable fix, and it supports the developer.
- **The game works offline.** Airplane mode stops most ads for free, though online features stop too.
- **You already pay for a VPN.** Check whether it has its own ad-blocking option before adding anything else.

For more detail on ads inside apps, read [how to block ads in iPhone apps](/block-ads-in-apps-iphone/). To understand what encrypted DNS does and doesn't protect, see [how to set up private DNS on iPhone](/private-dns-iphone/).
