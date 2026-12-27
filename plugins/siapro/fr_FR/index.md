---
layout: default
lang: fr_FR
title: Plugin SIA Pro
description: Documentation du plugin SIA Pro
pluginId: siapro
---

# Description

Plugin permettant de recevoir dans Jeedom les événements envoyés par une centrale
d'alarme via le protocole **SIA DC-09** (rapport à un centre de télésurveillance).

Modèles prévus : Ajax Systems, Hikvision AX PRO, Ksenia Security, ainsi que toute
centrale compatible SIA DC-09-2021.

> **Important**
>
> Le plugin est en cours de développement.

# Avertissement

Ce plugin est un développement indépendant. Il n'est ni officiel, ni approuvé, ni
soutenu par les fabricants de centrales d'alarme cités. Les noms et marques cités
appartiennent à leurs propriétaires respectifs et ne sont utilisés que pour désigner
les centrales compatibles.

Le plugin reçoit et décode les événements des centrales au moyen de la librairie open
source tierce [pysiaalarm](https://github.com/eavanvalkenburg/pysiaalarm) (licence
MIT), développée et maintenue par une communauté indépendante de l'auteur du plugin.

En conséquence :

- le plugin fonctionne avec les centrales qui respectent la norme SIA DC-09 et dont
  les messages sont compris par cette librairie ; une centrale qui s'écarte de la
  norme (format de message, codes d'événement propres au fabricant, horodatage,
  caractères accentués...) peut ne pas être reconnue, ou ne l'être que partiellement ;
- l'auteur fera son maximum pour prendre en charge une centrale qui ne suit pas
  strictement la norme ou qui n'est pas compatible avec la librairie, sans pouvoir
  garantir ni délai ni résultat : certaines corrections dépendent d'une évolution de
  la librairie tierce ;
- le plugin est un outil domotique : il ne remplace en aucun cas un centre de
  télésurveillance, ni le système de transmission prévu par le fabricant de la
  centrale.

Le plugin est fourni en l'état. Dans les limites autorisées par la loi applicable,
l'auteur ne saurait être tenu responsable d'un événement non reçu ou mal interprété,
d'une indisponibilité ou d'un dysfonctionnement du plugin résultant du comportement
d'une centrale ou de la librairie tierce, ni des dommages indirects liés à
l'utilisation du plugin.

# Versions supportées

| Composant | Version                                       |
|-----------|-----------------------------------------------|
| Jeedom    | >= 4.4.19                                     |
| Debian    | >= 12                                         |
| Systèmes  | Smart, Luna, Atlas, Raspberry Pi, Docker, DIY |

# Installation

Afin d'utiliser le plugin, vous devez le télécharger, l'installer et l'activer comme
tout plugin Jeedom depuis le Market.

Lors de l'activation, les dépendances nécessaires au fonctionnement du plugin sont
installées automatiquement.

# Configuration du plugin

Depuis la page de configuration du plugin :

- **Modèle** : modèle de la centrale d'alarme.
- **Numéro de port** : port TCP sur lequel Jeedom écoute les messages SIA. Il doit
  correspondre au port configuré sur la centrale.
- **Clé de cryptage** : clé AES de la centrale. Non utilisée pour l'instant : le chiffrement n'est pas encore géré.
- **Port socket interne** : port de communication entre Jeedom et le démon. À ne
  modifier qu'en cas de conflit avec un autre service.

Une fois la configuration enregistrée, démarrez le démon du plugin.

Sur la centrale, déclarez l'adresse IP de votre Jeedom et le port choisi comme
destination de télésurveillance SIA DC-09.

> **Important**
>
> Le chiffrement n'est pas encore géré : désactivez-le sur la centrale pour la
> destination Jeedom.

# Création des équipements

Les équipements sont créés automatiquement, à la réception du premier événement qui
les concerne : il n'y a rien à créer manuellement. Une alerte signale chaque nouvel
équipement.

Chaque événement SIA contient le **compte** de la centrale (son identifiant) et, le
plus souvent, un numéro de **secteur** (champ `ri` de la norme, appelé aussi groupe ou
partition selon les fabricants). L'équipement est choisi à partir de ces deux valeurs :

| Événement reçu                                  | Équipement               | Exemple de nom              |
|-------------------------------------------------|--------------------------|-----------------------------|
| sans secteur, ou secteur 0 (`ri0`, `ri0000`...) | Centrale, un par compte  | Centrale ABCDEF             |
| avec un secteur (`ri1`, `ri0003`...)            | Secteur, un par secteur  | Secteur 0003 (ABCDEF)       |

Le numéro de secteur est repris tel qu'il est envoyé par la centrale (`0003` reste
`0003`). Les événements liés à la centrale elle-même (test périodique, défaut secteur,
programmation...) sont généralement envoyés sans secteur ou en secteur 0 et mettent
donc à jour l'équipement Centrale.

Les détecteurs et les utilisateurs ne sont pas des équipements : leur numéro est
indiqué dans la commande **Adresse** de l'équipement qui reçoit l'événement.

Tous les comptes sont acceptés : une deuxième centrale configurée vers le même port
crée ses propres équipements.

L'onglet **Équipement** affiche le compte et le numéro de secteur.

Les messages de maintien de liaison envoyés par certaines centrales (message `NULL`)
sont acquittés mais ne mettent à jour aucun équipement.

# Commandes

Tous les équipements ont les mêmes commandes. Elles sont mises à jour à chaque
événement reçu par l'équipement et contiennent les valeurs du dernier événement.

| Commande    | Type          | Historisée | Description                                                                 |
|-------------|---------------|------------|-----------------------------------------------------------------------------|
| État        | Info (texte)  | Oui        | État de l'alarme : *Armé*, *Armé nuit*, *Désarmé* ou *Déclenché*            |
| Code        | Info (texte)  | Oui        | Code SIA de l'événement, sur 2 lettres (`BA`, `CL`, `OP`, `RP`...)           |
| Description | Info (texte)  | Non        | Description du code SIA, en anglais                                          |
| Type        | Info (texte)  | Non        | Type d'événement du code SIA, en anglais                                     |
| Concerne    | Info (texte)  | Non        | Ce que désigne l'adresse : *N° de zone*, *N° d'utilisateur*, *Non utilisé*... |
| Adresse     | Info (texte)  | Non        | Numéro qui suit le code dans le message : zone, utilisateur...              |

## État

L'état est déduit du code SIA reçu :

| Codes                                      | État        |
|--------------------------------------------|-------------|
| `CA` `CB` `CF` `CG` `CL` `CP` `CQ` `CS`    | Armé        |
| `NC` `NE` `NF` `NL`                        | Armé nuit   |
| `NO` `NP` `OA` `OB` `OG` `OP` `OQ` `OR` `OS` | Désarmé   |
| `BA` `HA` `JA` `PA` `TA`                   | Déclenché   |
| `BR` (fin d'alarme intrusion)              | état précédant le déclenchement |

Les autres codes (test, défaut, batterie faible...) ne modifient pas l'état. Un
changement d'état reçu sur la Centrale (sans secteur ou en secteur 0) est appliqué à
la Centrale et à tous les secteurs du même compte.

## Code, Description et Type

**Code** est le code d'événement de la norme SIA. **Description** et **Type** en
donnent la signification, issue de la librairie et donc en anglais. Par exemple :

| Code | Type                  | Description                                  |
|------|-----------------------|----------------------------------------------|
| `BA` | Burglary Alarm        | Burglary zone has been violated while armed  |
| `CL` | Closing Report        | System armed, normal                         |
| `OP` | Opening Report        | Account was disarmed                         |
| `RP` | Automatic Test        | Automatic communication test report          |

La commande **Code** étant historisée, elle permet de déclencher un scénario sur un
événement précis (par exemple `BA` pour une intrusion).

## Concerne et Adresse

**Adresse** est la valeur qui suit le code dans le message SIA. Sa signification dépend
du code, et c'est la commande **Concerne** qui l'indique :

- *Zone ou point*, *N° de zone* : numéro du détecteur (intrusion, sabotage, batterie
  faible...) ;
- *N° d'utilisateur* : numéro de l'utilisateur, du badge ou de la télécommande
  (armement, désarmement...) ;
- *N° de secteur* : numéro du secteur concerné (armement partiel...) ;
- *Non utilisé* : l'adresse n'a pas de signification (test périodique...).

L'adresse est reprise telle qu'elle est envoyée par la centrale (par exemple `0005`).
Certaines centrales y ajoutent un libellé, qui apparaît alors à la suite du numéro
(par exemple `0642^Interieur Garage Telecommande^`).

## Exemples

| Message reçu                  | Équipement            | État      | Code | Concerne          | Adresse |
|-------------------------------|-----------------------|-----------|------|-------------------|---------|
| `#ABCDEF\|Nri0/RP0000`        | Centrale ABCDEF       | inchangé  | RP   | Non utilisé       | 0000    |
| `#ABCDEF\|Nri1/CL501`         | Secteur 1 (ABCDEF)    | Armé      | CL   | N° d'utilisateur  | 501     |
| `#ABCDEF\|Nri1/BA005`         | Secteur 1 (ABCDEF)    | Déclenché | BA   | Zone ou point     | 005     |

# Changelog

[Voir le changelog](./changelog)

[Voir le changelog beta](./changelog_beta)

# Support

Si vous avez un problème, commencez par lire les derniers sujets en rapport avec le
plugin sur [community]({{site.forum}}/tag/plugin-{{page.pluginId}}).

Si malgré tout vous ne trouvez pas de réponse à votre question, n'hésitez pas à créer
un nouveau sujet en n'oubliant pas de mettre le tag du plugin
([plugin-{{page.pluginId}}]({{site.forum}}/tag/plugin-{{page.pluginId}})).

Il faudra au minimum fournir :

- une capture d'écran de la page santé Jeedom
- une capture d'écran de la page de configuration du plugin
- les logs disponibles du plugin, en niveau *INFO*, collés dans un `Texte préformaté`
  (bouton `</>` sur community), pas de fichiers !
- selon les cas, une capture d'écran de l'erreur rencontrée
