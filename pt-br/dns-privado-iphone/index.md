---
layout: guide
lang: pt-br
ref: dns
order: 2
permalink: /pt-br/dns-privado-iphone/
title: "DNS privado no iPhone: como configurar e ativar"
description: "Como ativar DNS privado no iPhone: o que é DNS criptografado, o caminho exato nos Ajustes, como usá-lo para bloquear anúncios e o que ele não faz."
date: 2026-12-07
faq:
  - q: "Onde fica o DNS privado no iPhone?"
    a: "Não existe um campo chamado DNS privado como no Android. Depois que um app ou perfil salva um DNS criptografado no iPhone, ele aparece em Ajustes, Geral, Gestão de VPN e Dispositivo, DNS. Ali a linha mostra Automático, que é o DNS da operadora ou do Wi-Fi, e você escolhe o perfil que instalou."
  - q: "DNS privado é a mesma coisa que VPN?"
    a: "Não. Uma VPN passa todo o seu tráfego por um túnel até outro servidor. O DNS privado só troca e criptografa a consulta que descobre o endereço dos sites e apps. Ele não esconde o seu endereço IP, não muda sua localização e não ocupa o espaço de VPN do iPhone, então funciona junto com a VPN do trabalho."
  - q: "Mudar o DNS deixa a internet mais lenta?"
    a: "Normalmente não dá para perceber. Com o Aura não há túnel: o iPhone só pergunta a outro servidor onde fica cada site, e o resto do tráfego segue direto. Como as requisições de anúncios bloqueadas nem são baixadas, as páginas e os apps ainda carregam menos coisa."
  - q: "Dá para bloquear anúncios no iPhone pelo DNS?"
    a: "Dá, em apps, jogos e navegadores. O DNS deixa sem resposta os domínios das redes de anúncios e dos rastreadores, então essas requisições não acontecem. A exceção são serviços como YouTube, Instagram e TikTok, que entregam anúncios pelos mesmos servidores do conteúdo. Nenhum bloqueador de DNS consegue tirar esses."
  - q: "Como desativar o DNS privado no iPhone?"
    a: "Volte em Ajustes, Geral, Gestão de VPN e Dispositivo, DNS e escolha Automático. Com o Aura há um atalho: um toque no app pausa a proteção neste iPhone, e outro toque liga de novo, sem precisar abrir os Ajustes. O perfil continua salvo para quando você quiser voltar a usar."
---
<div class="answer" markdown="1">
**Resposta curta:** o iPhone não tem um botão "DNS privado" como o Android. Para ativar, você instala um perfil de DNS criptografado — por um app como o Aura ou por um perfil de configuração — e depois escolhe esse perfil em **Ajustes → Geral → Gestão de VPN e Dispositivo → DNS**. Leva cerca de um minuto.
</div>

## O que é DNS, e o que muda quando ele é privado

Toda vez que você abre um site ou um app, o iPhone precisa descobrir em que endereço está o servidor. Quem responde é o **DNS**, uma espécie de agenda telefônica da internet: você pergunta um nome, ele devolve o número.

Por padrão, essa pergunta vai para o DNS da sua operadora ou da rede Wi‑Fi em que você está, e em muitos casos viaja sem criptografia. Na prática, quem administra a rede — a operadora, o Wi‑Fi do café, do hotel ou do aeroporto — consegue ver quais sites e serviços você está procurando.

Um **DNS privado** (ou DNS criptografado) faz a mesma pergunta por uma conexão protegida, usando DNS sobre HTTPS. Quem está no meio do caminho vê que existe uma conexão, mas não lê o que você consultou.

## Por que no iPhone é diferente do Android

No Android existe uma opção chamada "DNS privado" em que você digita o nome de um servidor. No iPhone, o DNS criptografado entra de outro jeito: um app salva um perfil de DNS usando o recurso que a Apple oferece para isso, ou você instala um perfil de configuração baixado de um provedor. Depois de salvo, o perfil aparece na tela de DNS dos Ajustes e você escolhe usá-lo.

O campo "Configurar DNS" dentro de cada rede Wi‑Fi é outra coisa: ali você troca o servidor só daquela rede, e a consulta continua sem criptografia.

## Como ativar o DNS privado no iPhone com o Aura

O Aura salva um perfil de DNS criptografado e mostra cada tela do caminho. Ele precisa do iOS 26 ou posterior.

1. Baixe o Aura e toque em **Configurar proteção**. O perfil Aura DNS é salvo no iPhone automaticamente.
2. Abra o app **Ajustes** e toque em **Geral** — é a primeira linha do bloco abaixo da sua Conta Apple.
3. Role até a última linha, **Gestão de VPN e Dispositivo**, e toque nela.
4. Toque em **DNS**. A linha ainda mostra *Automático*, que é o resolvedor da sua operadora.
5. Escolha **Aura**. Esse toque já ativa o DNS criptografado; não há mais nada a confirmar.
6. Volte para o Aura. O escudo faz uma verificação sozinho e mostra que você está protegido.

<img class="step" src="/assets/img/pt-br/08_encrypted_dns.webp" alt="Aura com o DNS criptografado ativo no iPhone" width="600" height="1304" loading="lazy">

A partir daí, o DNS criptografado vale no Wi‑Fi e nos dados móveis, sem conta e sem cadastro. O Aura não guarda o seu histórico de navegação. Se a filtragem parar de funcionar, ele pode avisar você com uma notificação, se você permitir.

## DNS privado como bloqueador de anúncios

Já que todo app passa pelo DNS antes de baixar qualquer coisa, o DNS é um bom lugar para bloquear anúncios no iPhone inteiro — não só no Safari. O Aura deixa sem resposta os domínios de redes de anúncios, rastreadores, telemetria e phishing e malware conhecidos. Sem endereço, a requisição não acontece e nada é baixado.

Você escolhe os filtros no app: **Ads & Trackers** (anúncios e rastreadores) e **Malware & Phishing**, cada um com nível Standard ou Strict, além de **Social Trackers** e **Safe Search**. Por trás deles estão listas públicas mantidas pela comunidade, como AdGuard DNS filter, OISD, AdAway, Phishing Army e URLhaus.

Na aba **Atividade** você vê, ao vivo, quais domínios seus apps consultaram e se cada um foi bloqueado ou permitido — por exemplo `googleads.g.doubleclick.net`, `app-measurement.com` ou `fingerprintjs.io`. A tela inicial mostra quantas ameaças foram barradas hoje e uma estimativa de quantos dados móveis você deixou de gastar. Se o assunto for jogo, veja o guia [como bloquear anúncios em jogos no iPhone](/pt-br/bloquear-anuncios-em-jogos-iphone/).

## O que o DNS privado não faz

- **Não é uma VPN e não esconde o seu IP.** Os sites continuam vendo o seu endereço; isso não é anonimato.
- **Não tira anúncios do YouTube, Instagram, Facebook ou TikTok.** Eles vêm dos mesmos servidores do conteúdo, e nenhum bloqueador de DNS consegue separar uma coisa da outra.
- **Não limpa a página.** Esconder o espaço vazio onde estava o anúncio é trabalho dos bloqueadores de conteúdo do Safari; o DNS não mexe no layout.
- **Pode ser sobreposto.** Se outro app de VPN ou de DNS estiver ativo, as configurações dele podem ter prioridade.

## Outras formas de ter DNS privado no iPhone

- **Perfil público instalado à mão (AdGuard DNS, NextDNS):** também é DNS criptografado e também pode bloquear anúncios. Você baixa e instala o perfil de configuração por conta própria, o que dá mais trabalho. O perfil gratuito do AdGuard DNS não mostra um registro do que cada app pediu.
- **Bloqueadores do Safari (1Blocker, AdGuard for Safari):** limpam muito bem as páginas no Safari, mas não funcionam em apps. Combinam bem com um DNS privado.
