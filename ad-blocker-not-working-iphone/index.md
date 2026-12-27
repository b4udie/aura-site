---
layout: guide
lang: en
ref: troubleshooting
order: 7
permalink: /ad-blocker-not-working-iphone/
title: "Ad Blocker Not Working on iPhone? Why You Still See Ads"
description: "Ad blocker not working on iPhone? Find out why you still see ads, from in-app ads and VPN conflicts to iOS 27 Connectivity Assist, and what to check."
date: 2026-12-27
faq:
  - q: "Why am I still seeing ads on my iPhone with an ad blocker?"
    a: "The most common things to check are these: your blocker only works in Safari and the ad is in an app, a VPN or another DNS app has taken over, iOS 27 Connectivity Assist is sending requests over mobile data, or the ad comes from the same servers as the content."
  - q: "Why did my ad blocker stop working after iOS 27?"
    a: "iOS 27 replaced Wi-Fi Assist with Connectivity Assist, which can use mobile data alongside Wi-Fi. AdGuard reports that this can let blocked ad requests through in some of its setups. Turning it off under Settings, Wi-Fi helped some people, but not everyone."
  - q: "Where is Connectivity Assist on iPhone?"
    a: "Open Settings, tap Wi-Fi, make sure Wi-Fi is on, then scroll down to Connectivity Assist. On earlier iOS versions the similar setting was called Wi-Fi Assist and sat in the mobile data settings. With it off, your iPhone won't use mobile data to help a weak Wi-Fi connection."
  - q: "Does a VPN stop an ad blocker from working?"
    a: "It can. A VPN or another DNS app can use its own DNS server, which takes over from the one your blocker set. To test this, disconnect the VPN, close the app where you saw the ad, open it again and see whether ads still appear."
  - q: "Can any ad blocker remove YouTube ads on iPhone?"
    a: "A DNS blocker can't. YouTube, like Instagram, Facebook and TikTok, sends ads from the same servers as its videos and posts, so blocking those servers would block the app. Where the service offers a paid ad-free plan, that is the reliable option."
---
<div class="answer" markdown="1">
**Short answer:** if your ad blocker is not working on iPhone, check where the ad appears. Safari blockers don't work inside apps. A VPN or another DNS app can override your blocker, iOS 27's Connectivity Assist can let some requests through, and no DNS blocker removes YouTube or Instagram ads.
</div>

## Quick checklist

Go through these in order. After each change, close the app where you saw the ad and open it again.

1. **Where is the ad?** If it's in an app or game, a Safari-only blocker can't reach it.
2. **Is a VPN or another DNS app on?** Turn it off for a moment and test.
3. **On iOS 27?** Try turning off **Connectivity Assist** in **Settings → Wi-Fi**.
4. **Using iCloud Private Relay?** Turn it off briefly to see whether anything changes.
5. **Is it YouTube, Instagram, Facebook or TikTok?** A DNS blocker can't remove those ads.

## 1. Your blocker only works in Safari

Many App Store ad blockers are **Safari content blockers**. Safari uses their rules to filter web pages, and other apps never see those rules. So a news site can look clean in Safari while the same publisher's app shows ads.

If the ad is **in Safari**:

1. Open **Settings → Apps → Safari → Extensions**.
2. Check that your blocker is turned on, including each of its parts if it lists several.
3. Check that you haven't allowed ads for that particular website in the blocker.
4. Reload the page.

If the ad is **in an app or game**, you need something that works for the whole phone, usually through **DNS**, the phone book apps use to find servers. A DNS blocker refuses to look up ad servers, so the ad isn't downloaded. Our guide to [blocking ads in iPhone apps](/block-ads-in-apps-iphone/) compares the options.

## 2. A VPN or another DNS app has taken over

If you run a VPN or a second DNS or "security" app, its DNS settings can take precedence over your blocker's. The blocker can look switched on while your lookups go somewhere else.

1. Open **Settings → General → VPN & Device Management**.
2. Tap **VPN** and disconnect any active connection. Also check inside the VPN app, which may reconnect by itself.
3. Go back and tap **DNS**. Make sure your blocker is selected, not *Automatic* or another app.
4. Open the app with the ad again.

If the ads stop with the VPN off, you've found the cause. If you need the VPN for work or privacy, check whether it has its own ad-blocking option. Don't turn off a work VPN if your employer requires it.

## 3. iOS 27: Connectivity Assist

iOS 27 replaced Wi-Fi Assist with **Connectivity Assist**, which uses mobile data in addition to Wi-Fi when you need a more reliable connection. Apple's [support page](https://support.apple.com/en-us/127686) says it is on by default if Wi-Fi Assist was on when you updated.

This matters for ad blocking. AdGuard [explains](https://adguard.com/kb/adguard-for-ios/solving-problems/how-to-fix-ad-blocking-in-apps-ios-27/) that in its split-tunnel mode, iOS can treat a blocked lookup as a Wi-Fi failure and repeat it over mobile data, outside the blocker.

Whether the same happens with a plain DNS profile is less clear. In a [public discussion](https://github.com/AdguardTeam/AdguardForiOS/issues/2529), some people say the built-in DNS setup blocks ads normally, while others still see them.

To try it:

1. Open **Settings** and tap **Wi-Fi**. Make sure Wi-Fi is on.
2. Scroll down to **Connectivity Assist** and turn it off. If you don't see it, check that mobile data is turned on.
3. Close the app that showed the ad, open it again and test.

This step has helped some people, but it isn't a guaranteed fix. The trade-off is that your iPhone won't lean on mobile data when Wi-Fi is weak. Apple also notes that you can turn it off for one network only, and gives an ad blocker on your router as an example. If ads remain, turn it back on if you prefer.

## 4. iCloud Private Relay

Private Relay is part of iCloud+ and protects Safari browsing and some other traffic. Advice online about it and ad blockers disagrees.

Apple's [Private Relay overview](https://www.apple.com/icloud/docs/iCloud_Private_Relay_Overview_Dec2021.pdf), dated December 2021, says that encrypted DNS set up by a profile or an app is used instead of Private Relay's own DNS. Behaviour may have changed since then, and some people report different results. A VPN-based or Safari-only blocker is a different case from a DNS profile.

The practical way to find out is to test:

1. Open **Settings**, tap your name, then **iCloud → Private Relay**.
2. Turn it off for a moment.
3. Reload the page or reopen the app.

If nothing changes, Private Relay probably isn't your problem, and you can turn it back on.

## 5. The ad comes from the same place as the content

**YouTube, Instagram, Facebook and TikTok** send ads from the same servers as their videos and posts. A DNS blocker can only allow or refuse a whole address, so blocking those ads would block the app too. Changing settings or switching to another DNS blocker won't help. That includes Aura.

The same applies to any app or game that serves promotions from its own servers. Your realistic options are the app's paid ad-free plan, where there is one, or putting up with the ads.

Also normal: an empty box where a banner used to be. The ad was blocked, but the space for it stayed.

## When Aura helps, and when it doesn't

Aura is an ad and tracker blocker that uses an encrypted DNS profile. It is not a VPN. It needs iOS 26 or later.

**It can help** when your current blocker only works in Safari and you see ads from ad networks inside apps and games, on Wi-Fi or mobile data. Its **Activity** log shows which addresses your apps looked up and whether each was blocked, which is useful when you're working out why an ad appeared. An optional notification tells you if filtering stops working.

**It won't help** with YouTube, Instagram, Facebook or TikTok ads, or with ads an app serves from its own servers. Another VPN or DNS app can take priority over it too. It doesn't hide your IP address. Rewarded "watch a video" ads in games will stop loading, so you won't get the reward unless you pause it.

We haven't verified how Aura behaves with Connectivity Assist, so treat step 3 as worth trying here as well.

To set it up:

1. Install Aura and tap **Set Up Protection**.
2. Open **Settings → General → VPN & Device Management → DNS** and choose **Aura**.
3. Return to Aura so the shield can check itself.

Aura is a free download with a 3-day free trial, then a subscription.

## Other options

- **A Safari content blocker**, if your ads are only on web pages. It can also hide empty ad boxes, which DNS blockers can't.
- **A public DNS profile** such as AdGuard DNS or NextDNS, installed by hand. It works at the DNS level, so the same limits apply.
- **The app's "remove ads" purchase**, which is often the most dependable choice for one app you use a lot.
- **Airplane mode** for games that work offline.
