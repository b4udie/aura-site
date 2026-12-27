---
lang: pl
ref: home
landing: true
permalink: /pl/
title: "Blokada reklam na iPhone w aplikacjach i grach"
description: "Aura to blokada reklam i śledzenia w aplikacjach i grach na iPhonie, nie tylko w Safari. Szyfrowany DNS, bez tunelu VPN i bez zakładania konta."
---
{%- assign img = "/assets/img/en/" -%}
<section class="hero">
  <div>
    <h1>Blokada reklam i śledzenia w aplikacjach na iPhonie</h1>
    <p class="lead">Blokery do Safari kończą pracę tam, gdzie kończy się Safari. Aura działa w całym iPhonie: w aplikacjach, grach i przeglądarkach. Nie pozwala im odnaleźć serwerów reklamowych i śledzących, więc nic stamtąd się nie pobiera.</p>
    {% include cta.html %}
  </div>
  <img class="shot" src="{{ img }}01_protected.webp" alt="Aplikacja Aura z włączoną ochroną (ekran w wersji angielskiej)" width="600" height="1304" fetchpriority="high">
</section>

<section class="points">
  <div class="card"><h3>Nie tylko Safari</h3><p>Sieci reklamowe i narzędzia analityczne są blokowane w całym telefonie: w grach, aplikacjach z wiadomościami i zakupami, w Chrome i w Safari.</p></div>
  <div class="card"><h3>To nie VPN</h3><p>Aura zmienia tylko to, który serwer DNS odpowiada na zapytania iPhone'a. Ruch nie przechodzi przez żaden tunel, więc internet nie zwalnia, a bateria nie zużywa się szybciej.</p></div>
  <div class="card"><h3>Bez konta i bez historii</h3><p>Nie trzeba się nigdzie rejestrować, a Aura nie przechowuje historii przeglądania. Zapytania DNS są szyfrowane.</p></div>
</section>

<h2>Jak to działa</h2>
<p>Aplikacje na iPhonie stale pytają o adresy takie jak <code>googleads.g.doubleclick.net</code> czy <code>applovin.com</code>. Żeby się z nimi połączyć, korzystają z DNS, czyli czegoś w rodzaju książki telefonicznej internetu: podają nazwę i dostają numer serwera.</p>
<p>Aura odpowiada na te zapytania. Dla domen reklamowych, śledzących oraz znanych stron phishingowych i ze złośliwym oprogramowaniem nie podaje adresu, więc połączenie nie dochodzi do skutku. Reszta działa jak zwykle. W dzienniku aktywności widać na żywo, o jakie domeny pytają aplikacje i co zostało zablokowane.</p>

<h2>Porównanie</h2>
<table class="compare">
  <thead><tr><th></th><th>Bloker treści w Safari</th><th>Bloker oparty na VPN</th><th>Aura</th></tr></thead>
  <tbody>
    <tr><td>Działa w aplikacjach i grach</td><td>Nie, tylko w Safari</td><td>Tak</td><td>Tak</td></tr>
    <tr><td>Kieruje ruch przez tunel</td><td>Nie</td><td>Tak</td><td>Nie</td></tr>
    <tr><td>Koliduje ze służbowym VPN</td><td>Nie</td><td>Często</td><td>Nie</td></tr>
    <tr><td>Ukrywa puste ramki po reklamach na stronach</td><td>Tak</td><td>Nie</td><td>Nie</td></tr>
    <tr><td>Blokuje reklamy w YouTube i na Instagramie</td><td>Częściowo, w Safari</td><td>Nie</td><td>Nie</td></tr>
  </tbody>
</table>

<h2>Czego Aura nie robi</h2>
<p>Żaden bloker DNS nie usunie reklam w YouTube, na Instagramie, Facebooku i TikToku, bo pochodzą one z tych samych serwerów co filmy i posty. Aura nie jest też VPN-em i nie ukrywa Twojego adresu IP.</p>

<h2>Konfiguracja krok po kroku</h2>
<ol>
  <li>Zainstaluj Aurę i uruchom w niej konfigurację ochrony. Aplikacja zapisze w iPhonie profil szyfrowanego DNS.</li>
  <li>Otwórz <strong>Ustawienia → Ogólne → VPN i urządzenia zarządzane → DNS</strong> i wybierz <strong>Aura</strong>.</li>
  <li>Wróć do Aury. Ochrona sama się sprawdzi i włączy.</li>
</ol>
<p>Aura wymaga systemu iOS 26 lub nowszego. Pobranie jest bezpłatne, na początek jest 3-dniowy okres próbny, a potem subskrypcja (tygodniowa lub roczna, cenę w złotych pokazuje App Store).</p>

<h2 id="guides">Poradniki</h2>
<ul class="guides-list">
{%- assign gs = site.pages | where: "lang", "pl" | where: "layout", "guide" | sort: "order" %}
{%- for g in gs %}
  <li><a href="{{ g.url }}">{{ g.title }}<span>{{ g.description }}</span></a></li>
{%- endfor %}
</ul>

<div class="get-app" style="margin-top:56px">
  <img src="/assets/img/icon-512.png" alt="" width="56" height="56">
  <p class="get-app-title">Wypróbuj Aurę na swoim iPhonie</p>
  {% include cta.html %}
</div>
