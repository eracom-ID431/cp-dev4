---
layout: page
title: EmDash
permalink: emdash.html
---

## Objectifs

Objectif de ce projet:

- Tester la création d'un site avec EmDash.
- Documenter le processus.
- Vérifier ce que l'on peut faire gratuitement, et ce que coûte p.ex. l'ajout d'un nom de domaine.
- Présenter ce travail à la classe.

## Tâches

- Compléter la documentation en ligne sous [https://cours-web.ch/emdash/](https://cours-web.ch/emdash/)

## Historique

Le 1er avril 2026, l'équipe de développement de CloudFlare a présenté un nouveau CMS: **EmDash**. 

![Interface de EmDash](img/emdash-interface-web.webp)

Ce CMS est basé sur Astro, un framework JavaScript. Il est présenté comme "un CMS sécurisé basé sur Astro, construit pour être le successeur spirituel de WordPress". Il utilise JavaScript au lieu du PHP.

On peut le déployer sur des hébergements comme CloudFlare, Netlify ou Vercel.

- 1er avril 2026: [Le post d'annonce](https://blog.cloudflare.com/emdash-wordpress/)
- 28 septembre 2026: [sortie de la version 1.0](https://emdashcms.com/blog/emdash-1-0). Voir la vidéo de lancement [sur X.com](https://x.com/EmDashCMS/status/2104568622337192369).

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">It's here https://t.co/kkyUiMmf8T</p>&mdash; EmDash CMS (@EmDashCMS) <a href="https://x.com/EmDashCMS/status/2104568622337192369?ref_src=twsrc%5Etfw">September 28, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

## Liens

Le site dédié : [https://emdashcms.com/](https://emdashcms.com/)

Le "Playground" qui permet de le tester: [https://try.emdashcms.com/playground](https://try.emdashcms.com/playground)

![Le playgroud de EmDash](img/emdash-playground.webp)

Explicatifs de terminologie Cloudflare:

- **D1** : un système de base de donnée (comme SQL), c'est le contenu.
- **R2** : système de stockage de données, ce sont les fichiers images. La limite du stockage gratuit est de 10 GB.

Tutoriels: 

- [Deploy EmDash on Cloudflare Workers: D1, R2 & Free Tier](https://www.bitdoze.com/deploy-emdash-cloudflare-workers/)