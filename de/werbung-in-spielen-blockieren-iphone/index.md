---
layout: guide
lang: de
ref: games
order: 1
permalink: /de/werbung-in-spielen-blockieren-iphone/
title: "Werbung in Spielen blockieren auf dem iPhone"
description: "Werbung in Spielen auf dem iPhone blockieren: warum Spiele so viel Werbung zeigen, wie ein DNS-Blocker sie stoppt und wo die ehrlichen Grenzen liegen."
date: 2026-12-07
faq:
  - q: "Kann man Werbung in Spielen blockieren?"
    a: "Ja, zum großen Teil. Ein DNS-Blocker verhindert, dass ein Spiel die Server von Werbenetzwerken wie Unity Ads oder AppLovin erreicht. Banner und Werbung zwischen den Levels laden dann meist nicht mehr. Werbung, die ein Spiel von seinen eigenen Servern lädt, lässt sich so nicht blockieren."
  - q: "Bekomme ich noch Belohnungen für Werbevideos?"
    a: "Meist nicht. Wenn das Werbevideo nicht laden kann, gibt es auch keine Münzen, Leben oder Extrazüge dafür. Wenn Sie eine Belohnung unbedingt möchten, pausieren Sie Aura kurz mit einem Tippen, sehen sich das Video an und schalten den Schutz danach wieder ein."
  - q: "Funktioniert das auch mit mobilen Daten?"
    a: "Ja. Das DNS-Profil gilt im WLAN und im Mobilfunknetz. Weil blockierte Werbung gar nicht erst geladen wird, sparen Sie dabei auch mobile Daten. Wie viel, zeigt Aura als Schätzung in der App an. Sie müssen beim Wechsel zwischen WLAN und Mobilfunk nichts umstellen, der Schutz bleibt einfach aktiv."
  - q: "Ist Aura ein VPN?"
    a: "Nein. Aura baut keinen Tunnel auf und leitet Ihren Datenverkehr nicht um. Es ändert nur, welcher DNS-Server die Adressabfragen Ihres iPhones beantwortet. Deshalb belegt Aura auch nicht den VPN-Platz und funktioniert neben einem VPN Ihres Arbeitgebers. Ihre IP-Adresse verbirgt Aura nicht."
  - q: "Hilft die Bildschirmzeit gegen Werbung in Spielen?"
    a: "Nein. Mit der Bildschirmzeit können Sie begrenzen, wie lange und welche Apps genutzt werden, und Käufe einschränken. Werbung innerhalb eines Spiels blockiert sie nicht. Dafür brauchen Sie einen Blocker, der systemweit wirkt, oder den Werbefrei-Kauf des Spiels. Für Offline-Spiele hilft auch der Flugmodus."
---
<div class="answer" markdown="1">
**Kurz gesagt:** Ja, auf dem iPhone lässt sich Werbung in Spielen größtenteils blockieren. Ein DNS-Blocker wie Aura verhindert, dass das Spiel die Server von Werbenetzwerken erreicht. Banner und Werbung zwischen den Levels laden dann meist nicht. Grenzen: Belohnungsvideos funktionieren ebenfalls nicht, und Werbung von den eigenen Servern des Spiels bleibt.
</div>

Ein Level geschafft, und schon läuft ein Werbevideo mit 30-Sekunden-Timer. Viele kostenlose Spiele finanzieren sich genau so. Die gute Nachricht: Sie müssen das nicht in jedem Spiel einzeln hinnehmen. Diese Anleitung zeigt, wie das Blockieren funktioniert, was es nicht kann und welche anderen Wege es gibt.

## Warum Spiele so viel Werbung zeigen

Die meisten Gratis-Spiele bauen ihre Werbung nicht selbst. Sie binden fertige Werbenetzwerke ein, etwa Unity Ads, AppLovin oder Google AdMob. Bevor eine Anzeige erscheint, muss das Spiel den Server des Netzwerks finden, zum Beispiel `unityads.unity3d.com` oder `googleads.g.doubleclick.net`.

Dafür fragt das iPhone beim sogenannten DNS nach. DNS ist so etwas wie das Telefonbuch des Internets: Eine App nennt einen Namen, das DNS liefert die passende Adresse. Genau hier setzt ein DNS-Blocker an. Bekommt das Spiel für die Werbeserver keine Adresse, kann es die Anzeige nicht laden.

Safari-Inhaltsblocker helfen hier übrigens nicht. Sie wirken nur in Safari, nicht in Spielen oder anderen Apps.

## So blockieren Sie Werbung in Spielen mit Aura

Aura speichert ein verschlüsseltes DNS-Profil auf Ihrem iPhone und nutzt dafür die DNS-Einstellungen von Apple. Domains von Werbenetzwerken, Trackern und bekannten Phishing- und Schadsoftware-Seiten werden nicht beantwortet, in jeder App, jedem Spiel und jedem Browser, im WLAN wie im Mobilfunknetz. Es ist kein VPN: Ihr Datenverkehr wird nicht umgeleitet, das Spiel läuft also nicht langsamer.

1. Installieren Sie Aura und tippen Sie auf **Schutz einrichten**. Das DNS-Profil wird automatisch gespeichert.
2. Öffnen Sie die App **Einstellungen** und tippen Sie auf **Allgemein**.
3. Scrollen Sie ganz nach unten zu **VPN und Geräteverwaltung**. Es ist die letzte Zeile.
4. Tippen Sie auf **DNS**. Dort steht noch **Automatisch**, also der DNS Ihres Anbieters.
5. Wählen Sie **Aura** statt **Automatisch**.
6. Kehren Sie zu Aura zurück. Der Schutz prüft sich selbst und schaltet sich ein.

<img class="step" src="/assets/img/de/02_no_vpn_games.webp" alt="Aura blockiert Anfragen von Spielen an Unity Ads und AppLovin" width="600" height="1304" loading="lazy">

Starten Sie danach ein Spiel, das sonst viel Werbung zeigt. Im Protokoll von Aura sehen Sie live, welche Domains das Spiel abfragt und welche blockiert werden. Typische Einträge sind `unityads.unity3d.com`, `applovin.com` oder `app-measurement.com`.

Aura benötigt iOS 26 oder neuer. Der Download ist kostenlos, danach folgt ein 3-tägiger Gratistest und anschließend ein Abo (wöchentlich oder jährlich, den Preis zeigt der App Store in Ihrer Währung).

## Was ein DNS-Blocker in Spielen nicht kann

Damit Sie wissen, was Sie erwarten können:

- **Belohnungsvideos fallen ebenfalls weg.** „Video ansehen für 50 Münzen“ funktioniert nicht, wenn das Video nicht laden darf. Die Belohnung gibt es dann auch nicht.
- **Manche Spiele zeigen ein leeres Feld** oder die Meldung, dass gerade keine Werbung verfügbar ist.
- **Werbung von den eigenen Servern des Spiels** lässt sich nicht blockieren, ohne das Spiel selbst zu blockieren. Das kann zum Beispiel Eigenwerbung für andere Spiele desselben Herstellers sein.
- **Wenn ein Spiel hängt oder nicht startet**, pausieren Sie Aura kurz mit einem Tippen und schalten den Schutz danach wieder ein.
- **Andere VPN- oder DNS-Apps** können Vorrang haben. Ist eine davon aktiv, greifen womöglich deren DNS-Einstellungen statt der von Aura.

Werbung auf YouTube, Instagram, Facebook oder TikTok kann kein DNS-Blocker entfernen, weil sie von denselben Servern kommt wie die Videos und Beiträge selbst.

## Andere Wege gegen Werbung in Spielen

Ein DNS-Blocker ist nicht der einzige Weg. Je nach Spiel passt etwas anderes besser:

- **Flugmodus:** Kostenlos und wirksam bei Spielen, die offline laufen. Online-Funktionen, Spielstände in der Cloud und Bestenlisten gehen dann allerdings nicht.
- **Werbefrei-Kauf:** Viele Spiele bieten einen In-App-Kauf „Werbung entfernen“ an. Das unterstützt die Entwickler und entfernt auch Werbung, die von deren eigenen Servern kommt.
- **Öffentliches DNS-Profil manuell installieren:** Anbieter wie AdGuard DNS oder NextDNS bieten ebenfalls DNS-Filter an, teils kostenlos. Das wirkt auf derselben Ebene wie Aura. Die Einrichtung ist etwas aufwendiger, und das kostenlose Profil von AdGuard DNS zeigt kein Protokoll pro App. Mehr dazu in unserer Anleitung zu [privatem DNS auf dem iPhone](/de/private-dns-iphone/).
- **Bildschirmzeit:** Gut, um Spielzeit zu begrenzen, blockiert aber keine Werbung.
