---
layout: default
lang: fr_FR
title: Plugin SIA Pro - Changelog
description: Changelog du plugin SIA Pro
---

# Changelog

>**IMPORTANT**
>
>S'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte.

## Refonte complète du plugin

>**ATTENTION**
>
>La version stable actuellement publiée repose sur l'ancienne architecture du plugin.
>Cette architecture n'est plus compatible avec les systèmes d'exploitation récents ni
>avec les environnements virtuels Python. Le plugin a été entièrement réécrit : la
>nouvelle version est disponible en beta et remplacera la version stable dès qu'elle
>sera validée.

### Pourquoi une refonte ?

L'ancienne version du plugin, dont le développement s'est arrêté en 2023, a été conçue
pour Jeedom 3 et les versions de Debian de l'époque :

- ses dépendances Python étaient installées directement dans le Python du système
  (`pip3 install`). Depuis Debian 12, le système refuse ce type d'installation
  (environnement Python « géré par le système », PEP 668) : les dépendances ne
  peuvent plus s'installer correctement sur une installation Jeedom récente ;
- elle n'utilisait pas d'environnement virtuel Python, devenu la norme pour les
  plugins Jeedom afin d'isoler leurs dépendances de celles du système et des autres
  plugins ;
- le décodage des messages SIA était entièrement développé dans le plugin, avec une
  adaptation spécifique pour chaque modèle de centrale, ce qui rendait la prise en
  charge de nouvelles centrales longue et fragile.

Plutôt que de corriger ces points un par un, le plugin a été entièrement réécrit sur
des bases actuelles :

- démon Python dans un environnement virtuel dédié (Python 3.12), installé
  automatiquement avec les dépendances du plugin ;
- décodage des messages par la librairie open source
  [pysiaalarm](https://github.com/eavanvalkenburg/pysiaalarm), qui suit la norme
  SIA DC-09 et est également utilisée par Home Assistant ;
- structure du plugin alignée sur le modèle officiel des plugins Jeedom ;
- Jeedom 4.4.19 et Debian 12 minimum.

### Ce qui change pour vous

- **Équipements** : les équipements sont désormais créés par centrale et par secteur
  (voir la documentation). Les équipements créés par l'ancienne version ne sont pas
  repris : il est conseillé de les supprimer après la mise à jour, puis d'adapter les
  scénarios qui les utilisent.
- **Commandes** : les commandes ont évolué, avec notamment une nouvelle commande
  **État** (armé, armé nuit, désarmé, déclenché).
- **Configuration** : vérifiez la configuration du plugin après la mise à jour, puis
  réinstallez les dépendances si elles ne sont pas marquées comme OK.
- **Chiffrement** : il n'est pas encore géré par la nouvelle version ; désactivez-le
  sur la centrale pour la destination Jeedom.

### Historique

L'historique des versions de l'ancienne architecture a été supprimé suite à la refonte
complète du plugin : il ne correspond plus au code actuel. Les évolutions de la
nouvelle version sont décrites dans le [changelog beta](./changelog_beta) et seront
reprises ici lors de sa publication en stable.

Si vous souhaitez tester la nouvelle version avant sa sortie en stable, installez la
version beta du plugin et faites vos retours sur
[community]({{site.forum}}/tag/plugin-{{page.pluginId}}).
