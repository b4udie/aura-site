---
lang: es
ref: home
landing: true
permalink: /es/
title: "Bloqueador de anuncios para iPhone, apps y juegos"
description: "Bloquea anuncios y rastreadores en apps, juegos y navegadores del iPhone con DNS cifrado. Aura no es una VPN y no pide cuenta. Para iOS 26 o posterior."
---
{%- assign img = "/assets/img/en/" -%}
<section class="hero">
  <div>
    <h1>Bloquea anuncios en tu iPhone, también en apps y juegos</h1>
    <p class="lead">Los bloqueadores para Safari solo funcionan en Safari. Aura actúa en todo el iPhone: juegos, apps y cualquier navegador. El teléfono no se conecta a los servidores de anuncios y rastreo bloqueados, así que no descarga nada de ellos.</p>
    {% include cta.html %}
  </div>
  <img class="shot" src="{{ img }}01_protected.webp" alt="Pantalla de Aura (en inglés) con la protección activada" width="600" height="1304" fetchpriority="high">
</section>

<section class="points">
  <div class="card"><h3>Más allá de Safari</h3><p>Las redes de anuncios y los servicios de analítica se bloquean en juegos, apps de noticias, tiendas, Chrome y Safari, con Wi-Fi o con datos móviles.</p></div>
  <div class="card"><h3>No es una VPN</h3><p>Aura solo cambia el servidor DNS, la agenda que usan las apps para encontrar servidores. Tu tráfico no pasa por ningún túnel, así que la conexión no se vuelve más lenta ni se gasta más batería.</p></div>
  <div class="card"><h3>Sin cuenta</h3><p>No tienes que registrarte y Aura no guarda tu historial de navegación. Las consultas DNS viajan cifradas.</p></div>
</section>

<h2>Qué hace Aura</h2>
<p>Las apps del iPhone preguntan todo el tiempo por direcciones como <code>googleads.g.doubleclick.net</code> o <code>applovin.com</code>. Aura no les da la dirección de los dominios conocidos de anuncios, rastreo, phishing (páginas que se hacen pasar por otras para robar datos) y software malicioso. Lo demás carga como siempre. En el registro de actividad ves qué dominios se bloquearon y cuáles se permitieron.</p>
<div class="gallery">
  <img src="{{ img }}02_no_vpn_games.webp" alt="Solicitudes de Unity Ads y AppLovin bloqueadas en juegos" width="600" height="1304" loading="lazy">
  <img src="{{ img }}03_activity.webp" alt="Registro de actividad con las consultas DNS de las apps" width="600" height="1304" loading="lazy">
  <img src="{{ img }}04_data_saver.webp" alt="Estimación de los datos móviles ahorrados" width="600" height="1304" loading="lazy">
  <img src="{{ img }}10_pause.webp" alt="Pausar la protección con un toque" width="600" height="1304" loading="lazy">
</div>

<h2>Comparación con otras opciones</h2>
<table class="compare">
  <thead><tr><th></th><th>Bloqueador para Safari</th><th>Bloqueador con VPN</th><th>Aura</th></tr></thead>
  <tbody>
    <tr><td>Funciona en apps y juegos</td><td>No</td><td>Sí</td><td>Sí</td></tr>
    <tr><td>Envía el tráfico por un túnel</td><td>No</td><td>Sí</td><td>No</td></tr>
    <tr><td>Oculta los huecos vacíos de los anuncios en páginas web</td><td>Sí</td><td>Depende de la app</td><td>No</td></tr>
    <tr><td>Bloquea anuncios en las apps de YouTube y Facebook</td><td>No</td><td>Depende de la app; si filtra por DNS, no</td><td>No</td></tr>
  </tbody>
</table>

<h2>Lo que Aura no puede hacer</h2>
<ul>
  <li>No bloquea los anuncios de <strong>YouTube, Instagram, Facebook y TikTok</strong>, porque llegan desde los mismos servidores que el contenido.</li>
  <li><strong>No es una VPN</strong>: no oculta tu dirección IP ni te hace anónimo.</li>
  <li>En los juegos, los videos con recompensa tampoco cargan, así que no recibirás ese premio.</li>
  <li>Si tienes activa una VPN u otra app de DNS, su configuración puede tener prioridad sobre la de Aura.</li>
</ul>

<h2>Cómo se configura</h2>
<ol>
  <li>Instala Aura y toca <strong>Configurar la protección</strong>. El perfil de DNS cifrado se guarda automáticamente.</li>
  <li>En el iPhone, abre la pantalla de DNS y elige <strong>Aura</strong>. El nombre del menú cambia según el español que uses:
    <ul>
      <li>Español de España: <strong>Ajustes → General → VPN y gestión de dispositivos → DNS</strong>.</li>
      <li>Español de Latinoamérica: <strong>Configuración → General → Admón. de dispositivos y VPN → DNS</strong>.</li>
    </ul>
  </li>
  <li>Vuelve a Aura. La app comprueba sola si la protección está activa.</li>
</ol>
<p>Aura requiere iOS 26 o posterior. La descarga es gratis e incluye 3 días de prueba gratis; después hace falta una suscripción semanal o anual. El precio en tu moneda aparece en el App Store.</p>
<p>¿Lo que más te molesta es la publicidad al jugar? Lee <a href="/es/bloquear-anuncios-en-juegos-iphone/">cómo bloquear anuncios en juegos de iPhone</a>, con opciones gratuitas que no necesitan Aura.</p>

<h2 id="guides">Guías</h2>
<ul class="guides-list">
{%- assign gs = site.pages | where: "lang", "es" | where: "layout", "guide" | sort: "order" %}
{%- for g in gs %}
  <li><a href="{{ g.url }}">{{ g.title }}<span>{{ g.description }}</span></a></li>
{%- endfor %}
</ul>

<div class="get-app" style="margin-top:56px">
  <img src="/assets/img/icon-512.png" alt="" width="56" height="56">
  <p class="get-app-title">Prueba Aura en tu iPhone</p>
  {% include cta.html %}
</div>
