---
layout: default
lang: fr_FR
title: Plugin Roborock Pro
description: Documentation du plugin Roborock Pro
pluginId: roborockpro
---

# Description

Plugin permettant de piloter vos aspirateurs et laveurs de sols **Roborock** via votre
compte cloud Roborock.

Il permet la détection et l'ajout automatique des robots associés à votre compte, la
remontée de leur état (batterie, statut, progression du nettoyage, erreurs
éventuelles) ainsi que leur pilotage : démarrage, mise en pause, arrêt, retour à la
base, choix du mode de nettoyage, de la puissance d'aspiration et du niveau d'eau.

Le plugin permet également de suivre l'usure des principaux consommables du robot
(brosses, filtre, capteurs...).

Les commandes disponibles dépendent du modèle et de la génération de votre robot : voir
la section [Utilisation et commandes](#utilisation-et-commandes) pour le détail par
famille de modèles.

La connexion à votre compte se fait de façon sécurisée par e-mail et code de
confirmation : aucun mot de passe n'est demandé ni stocké par le plugin.

# Avertissement

Ce plugin est un développement indépendant. Il n'est ni officiel, ni approuvé, ni
soutenu par Roborock. Les noms et marques cités appartiennent à leurs propriétaires
respectifs et ne sont utilisés que pour désigner les robots compatibles.

Le plugin communique avec les robots et les services en ligne du constructeur au moyen
de la librairie open source tierce
[python-roborock](https://github.com/Python-roborock/python-roborock), développée et
maintenue par une communauté indépendante de l'auteur du plugin. Cette librairie
exploite une interface de communication non documentée et non publique du
constructeur.

En conséquence :

- le constructeur peut à tout moment, sans préavis, modifier, restreindre ou arrêter
  cette interface, ses conditions d'accès ou les fonctionnalités proposées pour un
  robot ; tout ou partie du plugin peut alors cesser de fonctionner ;
- le rétablissement du fonctionnement dépend en premier lieu de l'adaptation de la
  librairie tierce ; l'auteur s'efforcera de mettre à jour le plugin dans un délai
  raisonnable, sans pouvoir garantir ni délai ni résultat ;
- les fonctionnalités disponibles dépendent du modèle et du firmware du robot ; la
  présence d'une commande dans le plugin ne garantit pas que le robot l'accepte ;
- les commandes envoyées au robot (démarrage, nettoyage, retour à la base...) le sont
  sous la seule responsabilité de l'utilisateur, qui doit s'assurer qu'elles sont sans
  danger dans la situation du robot.

Le plugin est fourni en l'état. Dans les limites autorisées par la loi applicable,
l'auteur ne saurait être tenu responsable d'une indisponibilité ou d'un
dysfonctionnement du plugin résultant d'une modification ou d'une interruption des
services du constructeur ou de la librairie tierce, ni des dommages indirects liés à
l'utilisation du plugin. L'achat du plugin donne accès à ses fonctionnalités telles
qu'elles existent au moment de l'achat, sans garantie de compatibilité future avec les
services du constructeur.

# Robots testés

Le plugin est conçu pour fonctionner avec l'ensemble des robots Roborock connectés au
cloud, mais les modèles suivants ont été officiellement testés :

| Robot                 | Nom interne (modèle)     |
|------------------------|--------------------------|
| Roborock Qrevo Master  | `roborock.vacuum.a117`  |
| Roborock Qrevo Curv    | `roborock.vacuum.a135`  |
| Roborock Qrevo Pro     | `roborock.vacuum.a101`  |
| Roborock S8            | `roborock.vacuum.a51`  |
| Roborock S8 Pro Ultra  | `roborock.vacuum.a70`  |
| Roborock Saros 20      | `roborock.vacuum.a288`  |
| Roborock S7 MaxV       | `roborock.vacuum.a27`  |
| Roborock Qrevo Edge 3 Pro | `roborock.vacuum.a296`  |
| Roborock S7 Max Ultra  | `roborock.vacuum.a65`  |
| Roborock S7            | `roborock.vacuum.a15`  |
| Roborock Qrevo S       | `roborock.vacuum.a104`  |
| Roborock Qrevo Curv Series | `roborock.vacuum.a159`  |
| Roborock Saros 10R     | `roborock.vacuum.a144`  |
| Roborock Qrevo Curv 2 Pro | `roborock.vacuum.a226`  |
| Roborock Q10 X5+       | `roborock.vacuum.ss09`  |

> **Remarque**
>
> Le Roborock Qrevo Edge 3 Pro et le Saros 20 Neo sont en réalité le même robot,
> commercialisé sous deux noms différents selon les marchés (source :
> [vacuumwars.com](https://vacuumwars.com/roborocks-ifa-2026-lineup/)).

# Versions supportées

| Composant | Version                                              |
|-----------|-------------------------------------------------------|
| Jeedom    | >= 4.4.19                                             |
| Systèmes  | Smart, Luna, Atlas, Raspberry Pi, Docker, DIY          |

# Installation

Afin d'utiliser le plugin, vous devez le télécharger, l'installer et l'activer comme
tout plugin Jeedom depuis le Market.

Lors de l'activation, les dépendances nécessaires au fonctionnement du plugin sont
installées automatiquement ; cette étape peut prendre jusqu'à une minute.

# Configuration du plugin

Depuis la page de configuration du plugin, renseignez l'**adresse e-mail** de votre
compte Roborock, puis enregistrez.

Vous pouvez également modifier le port utilisé par le démon du plugin, mais il n'est
recommandé de le faire qu'en cas de conflit avec un autre service.

Une fois l'e-mail renseigné, démarrez le démon du plugin.

# Connexion et synchronisation des robots

Depuis la page d'accueil du plugin, cliquez sur le bouton **Synchroniser**.

Roborock vous envoie alors par e-mail un code de confirmation. Une fenêtre s'affiche
dans Jeedom vous invitant à saisir ce code. Une fois le code validé, les robots
associés à votre compte sont automatiquement détectés et créés en tant qu'équipements
dans Jeedom.

> **Astuce**
>
> Les connexions suivantes se font automatiquement, sans qu'il soit nécessaire de
> ressaisir un code de confirmation.

# Utilisation et commandes

Les commandes créées pour un robot dépendent de sa famille de modèle : certaines
informations et actions sont communes à tous les robots, d'autres ne sont disponibles
que sur les modèles qui les supportent réellement.

## Commandes communes (tous les robots)

| Commande         | Type   | Unité | Description                                               |
|------------------|--------|-------|-----------------------------------------------------------|
| En ligne         | Info   |       | 1 si le robot est connecté                                |
| État             | Info   |       | État courant (en charge, en nettoyage, en pause, arrêté...) |
| Erreur           | Info   |       | Erreur éventuelle en cours                                |
| Batterie         | Info   | %     | Niveau de la batterie                                     |
| Démarrer         | Action |       | Démarre le nettoyage                                      |
| Arrêter          | Action |       | Arrête le nettoyage                                       |
| Retour à la base | Action |       | Renvoie le robot à sa base                                |

## Robots avec station complète (protocole V1)

Roborock Qrevo Master, Qrevo Curv, Qrevo Pro, Qrevo S, Qrevo Curv Series, Qrevo Curv 2
Pro, Qrevo Edge 3 Pro, S7 Max Ultra, S8 Pro Ultra, Saros 20 et Saros 10R.

En plus des commandes communes :

| Commande                        | Type            | Unité | Description                                                    |
|---------------------------------|-----------------|-------|----------------------------------------------------------------|
| Progression du nettoyage        | Info            | %     | Avancement du nettoyage en cours                               |
| État du dock                    | Info            |       | État de la station                                             |
| Erreur du dock                  | Info            |       | Erreur éventuelle de la station                                |
| Réservoir d'eau sale            | Info            |       | État du réservoir d'eau sale de la station                     |
| Réservoir d'eau propre          | Info            |       | État du réservoir d'eau propre de la station                   |
| Sac à poussière du dock         | Info            |       | État du sac à poussière de la station                          |
| Brosse principale               | Info            | %     | Durée de vie restante de la brosse principale                  |
| Brosse latérale                 | Info            | %     | Durée de vie restante de la brosse latérale                    |
| Filtre                          | Info            | %     | Durée de vie restante du filtre                                |
| Capteurs                        | Info            | %     | Temps restant avant le prochain nettoyage des capteurs         |
| Bac de nettoyage                | Info            | %     | Temps restant avant le prochain nettoyage du bac de la station |
| Pause                           | Action          |       | Met le nettoyage en pause                                      |
| Localiser                       | Action          |       | Le robot émet un son pour être retrouvé                        |
| Mode de nettoyage               | Action (liste)  |       | Modes supportés par le robot (Aspirer, Laver, Perso...), récupérés à la synchronisation |
| Puissance d'aspiration          | Action (liste)  |       | Puissances supportées par le robot, récupérées à la synchronisation |
| Quantité d'eau                  | Action (liste)  |       | Quantités d'eau supportées par le robot, récupérées à la synchronisation |
| Nettoyer la pièce               | Action (liste)  |       | Nettoie la pièce choisie ; pièces issues de la carte du compte Roborock |
| Routine                         | Action (liste)  |       | Exécute une routine enregistrée sur le compte Roborock         |
| Mode de nettoyage actuel        | Info (masquée)  |       | Valeur courante affichée dans la liste *Mode de nettoyage*     |
| Puissance d'aspiration actuelle | Info (masquée)  |       | Valeur courante affichée dans la liste *Puissance d'aspiration* |
| Quantité d'eau actuelle         | Info (masquée)  |       | Valeur courante affichée dans la liste *Quantité d'eau*        |

## Robots avec dock simple (protocole V1)

Roborock S7, S7 MaxV et S8.

En plus des commandes communes :

| Commande                        | Type            | Unité | Description                                                    |
|---------------------------------|-----------------|-------|----------------------------------------------------------------|
| Progression du nettoyage        | Info            | %     | Avancement du nettoyage en cours                               |
| État du dock                    | Info            |       | État du dock                                                   |
| Erreur du dock                  | Info            |       | Erreur éventuelle du dock                                      |
| Brosse principale               | Info            | %     | Durée de vie restante de la brosse principale                  |
| Brosse latérale                 | Info            | %     | Durée de vie restante de la brosse latérale                    |
| Filtre                          | Info            | %     | Durée de vie restante du filtre                                |
| Capteurs                        | Info            | %     | Temps restant avant le prochain nettoyage des capteurs         |
| Bac de nettoyage                | Info            | %     | S7 MaxV uniquement : temps restant avant le prochain nettoyage du bac |
| Pause                           | Action          |       | Met le nettoyage en pause                                      |
| Localiser                       | Action          |       | Le robot émet un son pour être retrouvé                        |
| Mode de nettoyage               | Action (liste)  |       | Modes supportés par le robot, récupérés à la synchronisation   |
| Puissance d'aspiration          | Action (liste)  |       | Puissances supportées par le robot, récupérées à la synchronisation |
| Quantité d'eau                  | Action (liste)  |       | Quantités d'eau supportées par le robot, récupérées à la synchronisation |
| Nettoyer la pièce               | Action (liste)  |       | Nettoie la pièce choisie ; pièces issues de la carte du compte Roborock |
| Routine                         | Action (liste)  |       | Exécute une routine enregistrée sur le compte Roborock         |
| Mode de nettoyage actuel        | Info (masquée)  |       | Valeur courante affichée dans la liste *Mode de nettoyage*     |
| Puissance d'aspiration actuelle | Info (masquée)  |       | Valeur courante affichée dans la liste *Puissance d'aspiration* |
| Quantité d'eau actuelle         | Info (masquée)  |       | Valeur courante affichée dans la liste *Quantité d'eau*        |

## Robots Q10 (protocole B01)

Roborock Q10 X5+. Ces robots utilisent un protocole de communication différent des
modèles classiques ; seul un socle de fonctionnalités de base est actuellement supporté.

En plus des commandes communes :

| Commande                        | Type            | Unité | Description                                                    |
|---------------------------------|-----------------|-------|----------------------------------------------------------------|
| Progression du nettoyage        | Info            | %     | Avancement du nettoyage en cours                               |
| Brosse principale               | Info            | %     | Durée de vie restante de la brosse principale                  |
| Brosse latérale                 | Info            | %     | Durée de vie restante de la brosse latérale                    |
| Filtre                          | Info            | %     | Durée de vie restante du filtre                                |
| Capteurs                        | Info            | %     | Temps restant avant le prochain nettoyage des capteurs         |
| Pause                           | Action          |       | Met le nettoyage en pause                                      |
| Reprendre                       | Action          |       | Reprend le nettoyage mis en pause (distinct de *Démarrer*)     |
| Mode de nettoyage               | Action (liste)  |       | Aspirer & Laver, Aspirer, Laver, Perso                         |
| Puissance d'aspiration          | Action (liste)  |       | Désactivé, Silencieux, Équilibré, Turbo, Max, Max+             |
| Quantité d'eau                  | Action (liste)  |       | Désactivé, Faible, Moyen, Élevé                                |
| Mode de nettoyage actuel        | Info (masquée)  |       | Valeur courante affichée dans la liste *Mode de nettoyage*     |
| Puissance d'aspiration actuelle | Info (masquée)  |       | Valeur courante affichée dans la liste *Puissance d'aspiration* |
| Quantité d'eau actuelle         | Info (masquée)  |       | Valeur courante affichée dans la liste *Quantité d'eau*        |

Non disponibles pour l'instant sur cette famille : nettoyage d'une pièce spécifique,
localisation, exécution de routines, informations détaillées du dock (état/erreur du
dock, réservoirs d'eau).

## Autres robots

> **Remarque**
>
> Un modèle V1 pas encore explicitement reconnu par le plugin ne dispose, en
> attendant, que des commandes communes à tous les robots.

Pour les autres robots B01 (Q7 et suivants), la détection est en place, mais leur
pilotage n'est pas encore implémenté : toute commande envoyée à ce type de robot
échoue avec un message explicite indiquant que la série n'est pas encore supportée.

# Fréquence de mise à jour

Le plugin combine les notifications en temps réel envoyées par le robot avec des
rafraîchissements périodiques automatiques, afin de garantir que les informations
affichées restent fiables et à jour :

- un rafraîchissement rapide (toutes les 10 secondes) pendant un nettoyage en cours,
- un rafraîchissement général (toutes les 30 secondes) le reste du temps,
- une reconnexion complète au canal d'information du robot (MQTT) toutes les heures,
  pour assurer la stabilité de la remontée des données sur la durée.

# Dépannage

Si une commande envoyée à un robot échoue (par exemple si celui-ci est occupé ou hors
ligne), une alerte s'affiche dans Jeedom en indiquant le robot concerné.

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
