---
layout: guide
lang: es
ref: games
order: 1
permalink: /es/bloquear-anuncios-en-juegos-iphone/
title: "Cómo bloquear anuncios en juegos de iPhone"
description: "Cómo bloquear anuncios en juegos de iPhone con DNS: pasos para iOS 26 y 27, qué anuncios no se pueden quitar y opciones gratis para jugar sin publicidad."
date: 2027-01-01
faq:
  - q: "¿Se pueden quitar todos los anuncios de los juegos en iPhone?"
    a: "Todos no, pero sí la mayoría. Al bloquear por DNS, el iPhone no encuentra los servidores de las redes de anuncios, y los banners y los anuncios a pantalla completa normalmente no cargan. Los anuncios que el juego envía desde sus propios servidores, como las ofertas de su tienda, siguen apareciendo."
  - q: "¿Cómo quitar los anuncios de los juegos gratis?"
    a: "Si el juego funciona sin conexión, activa el modo avión (modo de vuelo en Latinoamérica) y comprueba que el Wi-Fi también esté apagado. Otra opción es instalar a mano un perfil de DNS público que filtre anuncios, como el de AdGuard DNS. Requiere más pasos, pero no tienes que pagar la suscripción de una app."
  - q: "¿Por qué no recibo la recompensa si bloqueo los anuncios?"
    a: "Porque los videos que dan monedas o vidas vienen de las mismas redes de anuncios que se bloquean. Si el video no carga, el juego no entrega el premio. Cuando quieras una recompensa concreta, pausa el bloqueador, mira el video y vuelve a activar la protección al terminar."
  - q: "¿Un bloqueador de anuncios para Safari funciona en los juegos?"
    a: "No. Los bloqueadores de contenido de Safari solo actúan dentro de Safari, y los juegos no cargan sus anuncios a través de ese navegador. Para los juegos necesitas un método que funcione en todo el iPhone, como el bloqueo por DNS, o pagar la versión sin anuncios del propio juego."
  - q: "¿El bloqueo por DNS quita los anuncios de YouTube o TikTok?"
    a: "No. YouTube, Instagram, Facebook y TikTok envían los anuncios desde los mismos servidores que los videos y las publicaciones. El DNS solo ve el nombre del servidor, así que no puede separar una cosa de la otra. Esto vale para cualquier bloqueador por DNS, incluido Aura."
---
<div class="answer" markdown="1">
**Respuesta corta:** puedes bloquear la mayoría de los anuncios en juegos de iPhone con un DNS que filtre publicidad. El teléfono no encuentra los servidores de anuncios, y los banners y videos normalmente no cargan. Los bloqueadores para Safari no sirven en los juegos. Si juegas sin conexión, el modo avión es la opción gratuita más sencilla.
</div>

## Por qué hay tantos anuncios en los juegos gratis

Muchos juegos gratuitos ganan dinero con la publicidad. El desarrollador añade al juego el código de una o varias redes de anuncios. En cada pausa, por ejemplo al terminar un nivel, ese código pide un anuncio nuevo.

Antes de descargarlo, el iPhone tiene que saber dónde está el servidor. De eso se encarga el **DNS**, que funciona como una agenda de teléfonos: el juego pregunta "¿dónde está `unityads.unity3d.com`?" y recibe una dirección. Si nadie le da esa dirección, el anuncio no se descarga.

Estas son algunas direcciones de anuncios habituales:

- **Google AdMob**: `googleads.g.doubleclick.net`
- **Unity Ads**: `unityads.unity3d.com`
- **AppLovin**: `applovin.com`

Como el anuncio bloqueado no se descarga, tampoco gasta tus datos móviles.

### ¿Sirve desactivar el rastreo?

No para quitar anuncios. En **Privacidad y seguridad → Rastreo**, dentro de Ajustes (Configuración en Latinoamérica), decides si las apps pueden pedirte permiso para rastrearte. Es bueno para tu privacidad, pero el juego seguirá mostrando publicidad.

## Cómo bloquear anuncios en juegos con Aura

Aura configura el bloqueo por DNS por ti. Guarda en el iPhone un perfil de DNS cifrado con la función de DNS que ofrece Apple. **No es una VPN**: no hay túnel y tu tráfico no se desvía, solo cambia el servidor DNS. Por eso no hace más lenta la conexión ni gasta más batería.

Los nombres de los menús cambian según el español que tengas en el iPhone. Aquí van los dos:

1. Instala Aura (requiere iOS 26 o posterior) y toca **Configurar la protección**. El perfil de DNS se guarda automáticamente.
2. Abre **Ajustes** (en Latinoamérica, **Configuración**) y toca **General**.
3. Baja hasta el final y toca **VPN y gestión de dispositivos** (en Latinoamérica, **Admón. de dispositivos y VPN**).
4. Toca **DNS**. Por ahora está en modo automático.
5. Elige **Aura**.
6. Vuelve a Aura. La app comprueba sola si la protección está activa.
7. Juega un rato y abre **Actividad** en Aura para ver qué direcciones se bloquearon.

**Si es el iPhone de tu hijo o hija,** los pasos son los mismos, pero hay que hacerlos en ese teléfono. Ten en cuenta que Aura no tiene código de acceso: quien use el iPhone puede pausarla o cambiar el DNS. También conviene explicarle por qué ya no funcionan los videos con premio.

**Si tienes iOS 26 o iOS 27:** el manual del iPhone de Apple indica el mismo camino hasta el paso 3 en las dos versiones. El apartado **DNS** de los pasos 4 y 5 no aparece en esa página de Apple. Esos dos pasos se basan en iOS 26; en iOS 27, el nombre o el lugar del apartado podría ser distinto.

<img class="step" src="/assets/img/en/02_no_vpn_games.webp" alt="Pantalla de Aura (en inglés) con solicitudes de Unity Ads y AppLovin bloqueadas en juegos" width="600" height="1304" loading="lazy">

El filtro de anuncios y rastreadores (**Ads & Trackers** en inglés) tiene dos niveles: estándar (Standard) y estricto (Strict). Si todavía ves anuncios, prueba el estricto. El bloqueo usa listas públicas de la comunidad, como AdGuard DNS filter, OISD y AdAway.

La descarga es gratis e incluye 3 días de prueba gratis. Después necesitas una suscripción semanal o anual, con el precio que muestra el App Store en tu país.

## Qué anuncios no se pueden bloquear

- **Los videos con recompensa dejan de funcionar.** El "mira un video y gana monedas" usa las mismas redes de anuncios. Sin video no hay premio.
- **A veces queda un hueco vacío** o un aviso de que no hay anuncios disponibles.
- **Los anuncios propios del juego siguen ahí**, por ejemplo las ofertas de su tienda, porque salen de sus propios servidores.
- **Algún juego puede fallar.** Si se queda esperando un anuncio, pausa Aura con un toque y actívala después.
- **YouTube, Instagram, Facebook y TikTok** quedan fuera del alcance de cualquier bloqueador por DNS: los anuncios y el contenido llegan desde los mismos servidores.
- **Otra VPN o app de DNS** activa puede tener prioridad sobre Aura.
- **Aura no oculta tu dirección IP** ni te hace anónimo.

## Otras formas de jugar sin anuncios

- **Modo avión** (**modo de vuelo** en Latinoamérica). Es gratis y va bien con juegos que no necesitan conexión. Revisa que el Wi-Fi también esté apagado. A cambio, pierdes las partidas en línea, las clasificaciones y el guardado en la nube.
- **Pagar por quitar los anuncios dentro del juego**, si existe esa opción. Para un juego que usas a diario suele ser lo más cómodo, y el dinero llega a quien lo hizo. Antes de pagar, lee qué incluye la compra.
- **Instalar a mano un perfil de DNS público**, como AdGuard DNS o NextDNS. También bloquea por DNS. Lleva más pasos, y el perfil gratuito de AdGuard DNS no ofrece un registro por app.
- **Bloqueadores de contenido para Safari**, como 1Blocker o AdGuard for Safari. Son útiles para navegar en Safari, pero no actúan en los juegos.

La función **Tiempo de uso** (**Tiempo en pantalla** en Latinoamérica) sirve para limitar cuánto se juega, pero no bloquea anuncios.

### ¿Cuál te conviene?

Si juegas sin conexión, empieza por el modo avión: no cuesta nada y lo compruebas en un minuto. Si casi siempre juegas a lo mismo, mira cuánto cuesta quitar los anuncios en ese juego. Si cambias de juego a menudo o también te molesta la publicidad en otras apps, el bloqueo por DNS cubre todo el teléfono a la vez.

Para ver cómo funciona fuera de los juegos, visita la página del [bloqueador de anuncios para iPhone, apps y juegos](/es/).
