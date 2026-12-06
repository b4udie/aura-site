---
layout: guide
lang: de
ref: dns
order: 2
permalink: /de/private-dns-iphone/
title: "Private DNS auf dem iPhone: verschlüsseltes DNS einrichten"
description: "Private DNS auf dem iPhone einrichten: was verschlüsseltes DNS bringt, welche kostenlosen Profile es gibt und wie Sie damit Werbung in Apps blockieren."
date: 2026-12-07
faq:
  - q: "Hat das iPhone eine Einstellung für private DNS?"
    a: "Nicht als einfaches Eingabefeld wie bei vielen Android-Geräten. In den WLAN-Einstellungen können Sie zwar DNS-Server von Hand eintragen, diese Abfragen laufen aber unverschlüsselt und gelten nur für dieses eine WLAN. Verschlüsseltes DNS für alle Netze kommt auf dem iPhone über ein DNS-Profil oder eine App."
  - q: "Kann ich mit privatem DNS kostenlos Werbung auf dem iPhone blockieren?"
    a: "Ja. Es gibt kostenlose öffentliche DNS-Profile mit Werbefilter, zum Beispiel von AdGuard DNS. Sie laden das Profil von der Website des Anbieters und installieren es in den Einstellungen. Der Unterschied zu einer App wie Aura liegt in Einrichtung, Filterauswahl und Protokoll, nicht im Grundprinzip."
  - q: "Verbirgt verschlüsseltes DNS meine IP-Adresse?"
    a: "Nein. Verschlüsseltes DNS sorgt dafür, dass niemand unterwegs mitlesen kann, welche Adressen Ihr iPhone nachschlägt. Die Websites und Apps, mit denen Sie sich danach verbinden, sehen Ihre IP-Adresse weiterhin. Anonym werden Sie dadurch nicht. Wer seine IP-Adresse verbergen möchte, braucht dafür einen anderen Dienst als einen DNS-Filter."
  - q: "Wird mein iPhone durch privates DNS langsamer?"
    a: "Bei Aura nicht spürbar, weil kein Tunnel aufgebaut wird. Nur die DNS-Abfragen gehen an einen anderen Server, der restliche Datenverkehr läuft direkt wie bisher. Blockierte Werbung wird gar nicht erst geladen, was mobile Daten spart. Auch der Akku wird nicht zusätzlich belastet, weil keine Verbindung dauerhaft offengehalten werden muss."
---
<div class="answer" markdown="1">
**Kurz gesagt:** Ein privates, verschlüsseltes DNS richten Sie auf dem iPhone über ein DNS-Profil ein, das Sie unter Einstellungen → Allgemein → VPN und Geräteverwaltung → DNS auswählen. Es schützt Ihre Adressabfragen vor Mitlesern im WLAN und beim Mobilfunkanbieter. Mit Filter blockiert es zusätzlich Werbung und Tracker in allen Apps.
</div>

Wer nach „private DNS iPhone“ sucht, kennt die Funktion oft von Android. Auf dem iPhone heißt sie anders und funktioniert etwas anders. Diese Anleitung erklärt, was verschlüsseltes DNS bringt, welche kostenlosen Möglichkeiten es gibt und wie Sie es in wenigen Schritten einrichten.

## Was DNS ist und warum Verschlüsselung hilft

DNS ist das Telefonbuch des Internets. Jede App, die etwas laden will, fragt zuerst: Unter welcher Adresse finde ich diesen Server? Normalerweise beantwortet das der DNS-Server Ihres Mobilfunkanbieters oder des WLANs, in dem Sie gerade sind.

Diese Abfragen laufen standardmäßig unverschlüsselt. Im Café, im Hotel oder im Zug-WLAN kann der Betreiber des Netzes also sehen, welche Dienste Ihr iPhone ansteuert. Verschlüsseltes DNS, etwa DNS über HTTPS, packt die Abfragen in eine verschlüsselte Verbindung. Dann sehen weder das WLAN noch der Mobilfunkanbieter, welche Adressen nachgeschlagen werden.

Ein privates DNS kann noch mehr: Es kann bestimmte Adressen einfach nicht beantworten. Fragt eine App nach einem Werbe- oder Trackingserver, bekommt sie keine Antwort, und die Werbung wird nie geladen. So blockieren DNS-Filter Werbung nicht nur in Safari, sondern in allen Apps und Spielen.

## Kostenlose Möglichkeiten

Werbung auf dem iPhone kostenlos zu blockieren, ist möglich. Öffentliche DNS-Dienste wie **AdGuard DNS** oder **NextDNS** bieten Profile mit Werbefilter an, ganz oder teilweise kostenlos. Sie laden das Profil auf der Website des Anbieters herunter und installieren es in den Einstellungen Ihres iPhones.

Das funktioniert auf derselben Ebene wie Aura. Die Unterschiede sind praktischer Natur: Die Einrichtung über eine Website ist etwas aufwendiger, und das kostenlose Profil von AdGuard DNS zeigt Ihnen nicht, welche App welche Domain abgefragt hat. Wenn Ihnen ein einfacher Filter ohne Protokoll genügt, ist ein kostenloses Profil eine gute Wahl.

## Verschlüsseltes DNS mit Aura einrichten

Aura speichert ein verschlüsseltes DNS-Profil (DNS über HTTPS) auf Ihrem iPhone und nutzt dafür die DNS-Einstellungen von Apple. Es ist kein VPN: Ihr Datenverkehr wird nicht umgeleitet, es ändert sich nur, welcher Server die Adressabfragen beantwortet. Deshalb gibt es keinen Tempoverlust, und Aura funktioniert neben einem VPN Ihres Arbeitgebers.

1. Installieren Sie Aura und tippen Sie auf **Schutz einrichten**. Das Profil wird automatisch gespeichert.
2. Öffnen Sie die App **Einstellungen** und tippen Sie auf **Allgemein**.
3. Scrollen Sie ganz nach unten zu **VPN und Geräteverwaltung**.
4. Tippen Sie auf **DNS**. Dort steht noch **Automatisch**.
5. Wählen Sie **Aura**.
6. Kehren Sie zu Aura zurück. Der Schutz prüft sich selbst.

<img class="step" src="/assets/img/de/08_encrypted_dns.webp" alt="Aura nutzt verschlüsseltes DNS auf dem iPhone" width="600" height="1304" loading="lazy">

In der App können Sie Filter für Werbung und Tracker sowie für Schadsoftware und Phishing jeweils in einer normalen oder strengen Stufe wählen, dazu einen Filter für Tracker sozialer Netzwerke und SafeSearch. Dahinter stehen öffentliche Community-Listen wie der AdGuard DNS filter, OISD, AdAway, Phishing Army und URLhaus.

Das Protokoll zeigt live, welche Domains Ihre Apps abfragen und ob sie blockiert oder erlaubt wurden. Ein Zähler zeigt die heute blockierten Bedrohungen und, als Schätzung, die gesparten mobilen Daten. Ein Konto brauchen Sie nicht, und Aura speichert keinen Surfverlauf. Auf Wunsch meldet Aura sich, wenn die Filterung nicht mehr arbeitet.

Aura benötigt iOS 26 oder neuer. Der Download ist kostenlos, Sie können Aura 3 Tage gratis testen, danach läuft ein Abo (wöchentlich oder jährlich).

## Was privates DNS nicht leistet

- **Keine Anonymität:** Ihre IP-Adresse bleibt sichtbar. Verschlüsseltes DNS schützt die Abfragen, nicht Ihre Identität.
- **YouTube, Instagram, Facebook und TikTok:** Deren Werbung kommt von denselben Servern wie die Inhalte. Kein DNS-Blocker kann sie entfernen.
- **Leere Werbeflächen auf Webseiten:** DNS verhindert das Laden, kann die leere Fläche aber nicht ausblenden. Das können nur Safari-Inhaltsblocker wie 1Blocker oder AdGuard für Safari, die wiederum nicht in Apps wirken.
- **Andere VPN- oder DNS-Apps:** Ist eine davon aktiv, können deren DNS-Einstellungen Vorrang haben.

Wenn es Ihnen vor allem um Spiele geht, finden Sie Details in der Anleitung [Werbung in Spielen auf dem iPhone blockieren](/de/werbung-in-spielen-blockieren-iphone/).
