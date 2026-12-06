---
layout: guide
lang: en
ref: wifi
order: 5
permalink: /public-wifi-safe-iphone/
title: "Is Public Wi-Fi Safe on iPhone? What to Check"
description: "Is public Wi-Fi safe on iPhone? What the café or hotel network can and can't see, the real risks, iPhone settings to check, and how encrypted DNS helps."
date: 2026-12-07
faq:
  - q: "Can someone see what I do on public Wi-Fi on my iPhone?"
    a: "They can't read the content of apps and websites that use HTTPS, which is nearly all of them today. Whoever runs the network can see which servers your iPhone connects to and, with ordinary DNS, the names of the sites and services it looks up. Encrypted DNS hides those names; a VPN hides the rest."
  - q: "Is it safe to use banking apps on public Wi-Fi?"
    a: "Banking apps use encrypted connections, so the network can't read your login or balance. The bigger risk is being tricked into typing your details into a fake page. If you want to be extra careful, use mobile data for banking and payments, which avoids the shared network entirely."
  - q: "What does Weak Security mean under a Wi-Fi network on iPhone?"
    a: "iPhone shows Weak Security when a network uses no password or an old type of Wi-Fi encryption. On such a network, other people nearby have an easier time watching the traffic. It doesn't mean the network is malicious, but it's a good reason to rely on apps that encrypt everything and to avoid entering sensitive details."
  - q: "Do I need a VPN on public Wi-Fi?"
    a: "Not for most everyday use, because apps and websites already encrypt their content. A VPN adds a tunnel that hides which servers you connect to from the local network. Encrypted DNS is a lighter step that hides the names you look up without rerouting your traffic. Which one you need depends on how much you trust the network."
---
<div class="answer" markdown="1">
**Short answer:** public Wi‑Fi is mostly safe on an up-to-date iPhone, because apps and websites encrypt what you send. The remaining risks are fake networks, phishing pages, and the network seeing which sites and services you look up. Check the network name, avoid "Weak Security" networks for sensitive tasks, and use encrypted DNS.
</div>

## What the café or hotel network can see

When your iPhone joins a public network, everything it sends passes through equipment run by someone else: the café, the hotel, the airport, or whoever set up the hotspot.

The good news is that nearly every app and website now uses **HTTPS** or similar encryption. The network can't read your messages, passwords or card numbers inside those connections.

What the network *can* see is the outline of what you do:

- **Which names your iPhone looks up.** Before connecting anywhere, your phone asks a **DNS server**, the phone book apps use to find servers, for an address. Ordinary DNS lookups aren't encrypted, so the network can read names like your bank, your health app or a dating service, even though it can't see what you do there.
- **Which servers you connect to,** by their IP addresses.
- **When and how much** you use the connection.

## The real risks

- **Fake networks.** Anyone can create a hotspot called "Airport Free WiFi". If you join it, they control the network you're using.
- **Phishing pages.** A hostile network, or a link in a message, can lead you to a page that looks like your bank's sign-in page.
- **Tampered lookups.** On a hostile network, unencrypted DNS answers can be changed to send you to the wrong place.
- **Open networks.** Networks with no password, or old encryption, make it easier for other people nearby to watch traffic.

## How to use public Wi‑Fi more safely on iPhone

These steps use only built-in iPhone settings, except the last one.

1. **Check the exact network name** with staff, or on a sign at the venue, before joining. Be wary of two networks with nearly the same name.
2. **Look for "Weak Security".** In **Settings → Wi‑Fi**, tap the network. If iPhone shows *Weak Security*, avoid banking, shopping and signing in to accounts there, or switch to mobile data for those tasks.
3. **Don't let it rejoin on its own.** In the same screen, turn off **Auto-Join** for public networks you don't need again, or tap **Forget This Network** when you leave.
4. **Keep your Wi‑Fi address private.** In the network's settings, make sure **Private Wi‑Fi Address** isn't turned off. It stops the network recognising your iPhone by its hardware address.
5. **Update iOS.** Open **Settings → General → Software Update**. Security fixes matter more on networks you don't control.
6. **Encrypt your DNS lookups.** This hides the names you look up from the network and stops them being tampered with. You can do it with any encrypted DNS profile; one way is Aura:
    - Install Aura (iOS 26 or later) and tap **Set Up Protection**. The encrypted DNS profile is saved automatically.
    - Open **Settings → General → VPN & Device Management → DNS** (it says *Automatic*) and choose **Aura**.
    - Return to Aura. The shield checks itself.

<img class="step" src="/assets/img/en/06_secure_network.webp" alt="Aura keeping DNS lookups encrypted on public Wi-Fi" width="600" height="1304" loading="lazy">

## How Aura helps on public Wi‑Fi

Aura uses DNS over HTTPS, so your lookups travel encrypted to Aura's server instead of to the network's own DNS server. The café's equipment sees an encrypted connection, not the list of names. It works the same on any Wi‑Fi and on mobile data, so you don't have to remember to turn it on when you join a network.

While it answers your lookups, Aura also refuses known **phishing and malware domains** (from public lists such as Phishing Army and URLhaus), as well as ad and tracker domains. If a link leads to a known phishing site, the page simply doesn't load.

Aura is not a VPN. There's no tunnel, so it doesn't slow your connection or drain the battery, and it doesn't occupy the VPN slot if you already use one for work. It has no account and doesn't keep your browsing history. It's free to download with a 3-day free trial, then a weekly or annual subscription.

## Honest limits

- **Encrypted DNS isn't a VPN.** The network can still see which servers you connect to by IP address, and when. Only the names you look up are hidden.
- **Your IP address isn't hidden** from the sites and apps you use.
- **New phishing sites won't be on any list yet.** Blocklists only know sites that have been reported. Still check the address before typing a password.
- **It can't make a fake network trustworthy.** It protects your lookups on that network; it doesn't vet the network itself.
- **Another VPN or DNS app can take over.** If one is active, its DNS settings can take precedence over Aura's.

## Alternatives

- **Use mobile data** for banking, payments and anything sensitive. It avoids the shared network entirely, and you can share it with a laptop through Personal Hotspot.
- **A VPN** encrypts all your traffic, not just DNS, which hides even which servers you connect to from the local network. The trade-off is that everything is routed through the VPN provider's servers, so choose one you trust.
- **Other encrypted DNS profiles,** such as those from AdGuard DNS or NextDNS, protect lookups the same way. You install them by hand.

For a fuller explanation of encrypted DNS and where iOS keeps the setting, see [how to set up private DNS on iPhone](/private-dns-iphone/). If you also want to stop apps reporting on you, read [how to block trackers on iPhone](/block-trackers-iphone/).
