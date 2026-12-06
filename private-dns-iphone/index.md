---
layout: guide
lang: en
ref: dns
order: 3
permalink: /private-dns-iphone/
title: "How to Set Up Private DNS on iPhone"
description: "How to set up private, encrypted DNS on iPhone: what DNS is, why it isn't private by default, where iOS keeps the setting, and what it does not protect."
date: 2026-12-07
faq:
  - q: "Does iPhone have a Private DNS setting like Android?"
    a: "Not as a single switch. Android lets you type a Private DNS hostname in Settings. On iPhone, encrypted DNS comes from a DNS profile, installed by an app or downloaded from a DNS provider. Once installed, you pick it in Settings, General, VPN & Device Management, DNS."
  - q: "Is encrypted DNS the same as a VPN?"
    a: "No. A VPN sends all of your traffic through a tunnel to another server. Encrypted DNS only protects the lookups your iPhone makes to find servers, the phone book step. Your traffic still goes directly to the sites and apps you use, so there is no tunnel and no slowdown, but your IP address isn't hidden."
  - q: "Does private DNS work on mobile data?"
    a: "Yes, when it comes from a DNS profile. A profile selected under VPN & Device Management applies on Wi-Fi and mobile data. The manual Configure DNS option in Wi-Fi settings is different: it only applies to that one Wi-Fi network and isn't encrypted."
  - q: "How do I turn private DNS off on iPhone?"
    a: "Open Settings, General, VPN & Device Management, DNS, and choose Automatic. Your iPhone goes back to the DNS server of your Wi-Fi network or carrier. If you use Aura, you can also pause it with one tap in the app."
---
<div class="answer" markdown="1">
**Short answer:** private DNS on iPhone means using an encrypted DNS profile instead of your network's default. Install one from an app or a DNS provider, then choose it in **Settings → General → VPN & Device Management → DNS**. Your lookups are then encrypted on Wi‑Fi and mobile data. It doesn't hide your IP address.
</div>

## What DNS is, in plain words

Every time an app or website loads, your iPhone first has to find the server it needs. It does this by asking a **DNS server**, which works like a phone book: you ask for a name such as `apple.com` and get back a number (an IP address) to connect to. This happens hundreds of times a day, quietly, for every app.

By default, your iPhone uses whatever DNS server the Wi‑Fi network or your mobile carrier gives it. Its settings show this as *Automatic*.

## Why default DNS isn't private

Classic DNS lookups travel unencrypted. That means:

- **The network you're on can read them.** On public Wi‑Fi at a café, hotel or airport, whoever runs the network can see the list of names your phone looks up, even when the sites themselves use HTTPS.
- **Your carrier or home internet provider can read them,** because by default you're using their DNS server.
- **Lookups can be tampered with** on a hostile network, sending you to the wrong address.

**Encrypted DNS** fixes the reading and tampering part. Your lookups travel inside an encrypted connection to a DNS server you chose, so the network in between can't see or change them. iPhones support two kinds: DNS over HTTPS (DoH) and DNS over TLS (DoT). For you, the result is the same.

## How private DNS works on iPhone

Android has a "Private DNS" switch where you type a server name. iPhone works differently: encrypted DNS comes as a **DNS profile**. An app can save one using Apple's DNS settings, or you can download one from a DNS provider's website. iOS then lists the profile under **VPN & Device Management → DNS**, and you choose which one to use.

A profile chosen there works on Wi‑Fi and mobile data. You may also have seen **Configure DNS** in the settings of a Wi‑Fi network. That's an older, separate option: it applies to that one network only, and the servers you type there aren't encrypted.

## How to set up private DNS on iPhone with Aura

Aura is one way to get an encrypted DNS profile without downloading files or typing addresses. It uses DNS over HTTPS and Apple's own DNS settings API. It is not a VPN: there's no tunnel, so no speed loss or battery drain, and a work VPN keeps working. It also blocks ad, tracker and known phishing and malware domains while it answers your lookups.

1. Install Aura (iOS 26 or later) and tap **Set Up Protection**. The encrypted DNS profile is saved to your iPhone automatically.
2. Open **Settings** and tap **General**.
3. Scroll to the very last row, **VPN & Device Management**, and tap it.
4. Tap **DNS**. It says *Automatic*, which is your network's or carrier's DNS.
5. Tap **Aura**. That single tap turns encrypted DNS on; there's nothing else to confirm.
6. Return to Aura. The shield checks itself and shows whether protection is working.

<img class="step" src="/assets/img/en/08_encrypted_dns.webp" alt="Aura using encrypted DNS so lookups can't be read on the network" width="600" height="1304" loading="lazy">

To check it at any time, go back to **Settings → General → VPN & Device Management → DNS**: Aura should be the selected option. Inside Aura, the **Activity** log shows the lookups your apps make as they happen, and you can turn on an optional notification that tells you if filtering stops working.

Aura has no account, and it doesn't keep your browsing history. It's free to download with a 3-day free trial, then a weekly or annual subscription.

## What private DNS does not do

Encrypted DNS is a real privacy improvement, but it's easy to expect more from it than it gives:

- **It doesn't hide your IP address.** The sites and apps you connect to still see it. It isn't anonymity.
- **It isn't a VPN.** Only the lookups are protected. The rest of your traffic goes directly where it was going, protected by whatever encryption the app or site uses (today, usually HTTPS).
- **The network can still see which servers you connect to,** by their IP address, even though it can no longer read the names you looked up.
- **Only one DNS setting wins.** If another VPN or DNS app is active, its DNS settings can take precedence over the profile you chose.
- **You trust the DNS provider instead.** Your lookups now go to the provider you picked, so pick one whose privacy approach you're comfortable with.

## Other ways to get private DNS on iPhone

- **Public DNS providers.** AdGuard DNS and NextDNS publish DNS profiles you can download in Safari and install. After installing, you select them in the same DNS screen. They're encrypted like Aura's; setup takes more steps, and AdGuard DNS's free profile doesn't show a per-app log.
- **Your own server.** Technical users sometimes run a home DNS blocker such as Pi-hole. It's powerful but tricky to use away from home; see [Pi-hole on iPhone](/pihole-on-iphone/).
- **A VPN.** If you want all of your traffic encrypted on a network you don't trust, not just DNS, a VPN does that, at the cost of routing everything through someone else's server.

If you're setting this up mainly for café or hotel networks, read [is public Wi‑Fi safe on iPhone](/public-wifi-safe-iphone/) for what else to check.
