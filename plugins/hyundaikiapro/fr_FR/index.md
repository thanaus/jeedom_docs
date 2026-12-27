---
layout: default
lang: fr_FR
title: Plugin Hyundai - Kia Connect Pro
description: Documentation du plugin Hyundai - Kia Connect Pro
pluginId: hyundaikiapro
---

# Description

> **Plugin en cours de développement**
>
> Les fonctionnalités décrites ci-dessous ne sont pas encore toutes disponibles.

Plugin permettant de connecter vos véhicules **Kia**, **Hyundai** et **Genesis** à
Jeedom via le cloud du constructeur (Kia Connect, Hyundai Bluelink, Genesis Connected
Services).

L'objectif est de remonter l'état de vos véhicules (batterie, autonomie, charge,
verrouillage, position...) et de permettre leur pilotage à distance (verrouillage,
climatisation, charge...) selon les possibilités offertes par votre véhicule et votre
région.

# Avertissement

Ce plugin est un développement indépendant. Il n'est ni officiel, ni approuvé, ni
soutenu par Kia, Hyundai ou Genesis. Les noms et marques cités appartiennent à leurs
propriétaires respectifs et ne sont utilisés que pour désigner les véhicules
compatibles.

Le plugin communique avec les services en ligne du constructeur au moyen de la
librairie open source tierce
[hyundai_kia_connect_api](https://github.com/Hyundai-Kia-Connect/hyundai_kia_connect_api)
(licence MIT), développée et maintenue par une communauté indépendante de l'auteur du
plugin. Cette librairie exploite une interface de communication non documentée et non
publique du constructeur.

En conséquence :

- le constructeur peut à tout moment, sans préavis, modifier, restreindre ou arrêter
  cette interface, ses conditions d'accès ou les fonctionnalités proposées pour un
  véhicule ou une région ; tout ou partie du plugin peut alors cesser de fonctionner ;
- le rétablissement du fonctionnement dépend en premier lieu de l'adaptation de la
  librairie tierce ; l'auteur s'efforcera de mettre à jour le plugin dans un délai
  raisonnable, sans pouvoir garantir ni délai ni résultat ;
- les fonctionnalités disponibles dépendent du véhicule, de son équipement, de son
  abonnement aux services connectés et de la région ; la présence d'une commande dans
  le plugin ne garantit pas que le véhicule l'accepte ;
- les commandes envoyées au véhicule (verrouillage, charge, climatisation, fenêtres...)
  le sont sous la seule responsabilité de l'utilisateur, qui doit s'assurer qu'elles
  sont sans danger dans la situation du véhicule ; elles sont également soumises aux
  limites d'utilisation fixées par le constructeur.

Le plugin est fourni en l'état. Dans les limites autorisées par la loi applicable,
l'auteur ne saurait être tenu responsable d'une indisponibilité ou d'un
dysfonctionnement du plugin résultant d'une modification ou d'une interruption des
services du constructeur ou de la librairie tierce, ni des dommages indirects liés à
l'utilisation du plugin. L'achat du plugin donne accès à ses fonctionnalités telles
qu'elles existent au moment de l'achat, sans garantie de compatibilité future avec les
services du constructeur.

# Versions supportées

| Composant | Version                                       |
|-----------|-----------------------------------------------|
| Jeedom    | >= 4.4.19                                     |
| Systèmes  | Smart, Luna, Atlas, Raspberry Pi, Docker, DIY |

# Installation

Afin d'utiliser le plugin, vous devez le télécharger, l'installer et l'activer comme
tout plugin Jeedom depuis le Market.

Lors de l'activation, les dépendances nécessaires au fonctionnement du plugin sont
installées automatiquement ; cette étape peut prendre jusqu'à une minute.

# Configuration du plugin

Depuis la page de configuration du plugin, renseignez :

- l'**adresse e-mail** de votre compte constructeur ;
- le **mot de passe** de votre compte ;
- le **code PIN** de l'application Kia Connect / Hyundai Bluelink (facultatif, mais
  nécessaire pour certaines actions, voir [Code PIN](#code-pin)).

Vous pouvez également modifier le port utilisé par le démon du plugin, mais il n'est
recommandé de le faire qu'en cas de conflit avec un autre service.

Une fois la configuration enregistrée, démarrez le démon du plugin.

> **Important : identifiants à saisir**
>
> Saisissez l'adresse e-mail et le **vrai mot de passe** de votre compte constructeur,
> y compris pour les comptes européens : aucun refresh token n'est nécessaire.
>
> Si vous aviez saisi un ancien refresh token dans le champ *Mot de passe*,
> remplacez-le par votre mot de passe.

# Découverte des véhicules

Au démarrage du démon, le plugin détecte les véhicules associés à votre compte et les
crée automatiquement en tant qu'équipements dans Jeedom (une alerte signale chaque
nouveau véhicule). Le nom de l'équipement reprend le surnom du véhicule défini dans
l'application constructeur.

L'état des véhicules est ensuite mis à jour toutes les 5 minutes à partir des
dernières informations connues du cloud, sans réveiller la voiture.

L'onglet **Équipement** affiche les informations fixes du véhicule : VIN (flouté,
visible au survol), modèle, motorisation et date d'immatriculation.

# Véhicules testés

| Véhicule              | Motorisation                     | Région |
|-----------------------|----------------------------------|--------|
| Kia e-Niro            | Électrique (EV)                  | Europe |
| Hyundai Tucson PHEV   | Hybride rechargeable (PHEV)      | Europe |

D'autres véhicules peuvent fonctionner : les commandes créées dépendent de la
motorisation du véhicule, complétées par des commandes liées au protocole de
communication de la voiture (par exemple **Branché sur**) et par des commandes propres
à certains modèles (par exemple les fenêtres du Tucson). Pour une motorisation sans commandes dédiées (hybride,
thermique...), seules les commandes communes sont créées et un avertissement est
écrit dans les logs du plugin.

# Commandes

## Commandes communes (tous les véhicules)

| Commande                  | Type   | Unité | Description                                          |
|---------------------------|--------|-------|------------------------------------------------------|
| Verrouillé                | Info   |       | 1 si le véhicule est verrouillé                      |
| Kilométrage               | Info   | km    | Compteur kilométrique                                |
| Batterie 12V              | Info   | %     | Niveau de la batterie 12V (accessoires)              |
| Position                  | Info   |       | Position GPS (latitude,longitude)                    |
| Dernière mise à jour      | Info   |       | Date des dernières informations remontées            |
| Alerte pression des pneus | Info   |       | 1 si une alerte de pression des pneus est active     |
| Coffre ouvert             | Info   |       | 1 si le coffre est ouvert                            |
| Moteur en marche          | Info   |       | 1 si le véhicule est démarré                         |
| Portes ouvertes           | Info   |       | 1 si au moins une porte est ouverte                  |
| Capot ouvert              | Info   |       | 1 si le capot est ouvert                             |
| Climatisation active      | Info   |       | 1 si la climatisation est en marche                  |
| Dégivrage actif           | Info   |       | 1 si le dégivrage est en marche                      |
| Verrouiller               | Action |       | Verrouille le véhicule                               |
| Déverrouiller             | Action |       | Déverrouille le véhicule                             |
| Rafraîchir                | Action |       | Réveille la voiture et récupère son état en direct   |

## Kia e-Niro (électrique)

En plus des commandes communes :

| Commande                      | Type             | Unité     | Description                                          |
|-------------------------------|------------------|-----------|------------------------------------------------------|
| Batterie                      | Info             | %         | Niveau de la batterie de traction                    |
| Autonomie                     | Info             | km        | Autonomie électrique                                 |
| En charge                     | Info             |           | 1 si la charge est en cours                          |
| Branché                       | Info             |           | Câble de charge branché                              |
| Branché sur                   | Info             |           | Non branché, Charge rapide (DC) ou Prise domestique / AC |
| Temps de charge restant       | Info             | min       | Durée estimée de la charge en cours                  |
| Temps de charge sur prise domestique | Info      | min       | Durée estimée d'une charge sur prise domestique      |
| Temps de charge sur borne     | Info             | min       | Durée estimée d'une charge sur borne AC              |
| Temps de charge rapide        | Info             | min       | Durée estimée d'une charge rapide DC                 |
| Début heures creuses          | Info             |           | Heure de début des heures creuses                    |
| Fin heures creuses            | Info             |           | Heure de fin des heures creuses                      |
| Limite de charge AC actuelle  | Info             | %         | Limite de charge en courant alternatif               |
| Limite de charge DC actuelle  | Info             | %         | Limite de charge en courant continu (charge rapide)  |
| Consommation moyenne 30 jours | Info             | kWh/100km | Consommation moyenne sur les 30 derniers jours       |
| Charge programmée             | Info             |           | 1 si la charge programmée est activée                |
| Démarrer la charge            | Action           |           | Démarre la charge                                    |
| Arrêter la charge             | Action           |           | Arrête la charge                                     |
| Limite de charge AC           | Action (curseur) | %         | Règle la limite AC, de 50 à 100 % par pas de 10      |
| Limite de charge DC           | Action (curseur) | %         | Règle la limite DC, de 50 à 100 % par pas de 10      |
| Démarrer la climatisation     | Action           |           | Lance la climatisation pour 15 minutes               |
| Arrêter la climatisation      | Action           |           | Arrête la climatisation                              |
| Température climatisation     | Action (curseur) | °C        | Température utilisée au démarrage de la climatisation, de 16 à 28 °C (21 °C par défaut) |

## Hyundai Tucson PHEV (hybride rechargeable)

En plus des commandes communes :

| Commande                  | Type             | Unité | Description                                          |
|---------------------------|------------------|-------|------------------------------------------------------|
| Batterie                  | Info             | %     | Niveau de la batterie de traction                    |
| Autonomie électrique      | Info             | km    | Autonomie en mode électrique                         |
| Niveau de carburant       | Info             | %     | Niveau du réservoir                                  |
| Autonomie carburant       | Info             | km    | Autonomie avec le carburant                          |
| Autonomie totale          | Info             | km    | Autonomie électrique + carburant                     |
| Carburant bas             | Info             |       | 1 si le niveau de carburant est bas                  |
| En charge                 | Info             |       | 1 si la charge est en cours                          |
| Branché                   | Info             |       | Câble de charge branché                              |
| Branché sur               | Info             |       | Non branché, Charge rapide (DC) ou Prise domestique / AC (selon le protocole, voir ci-dessous) |
| Temps de charge restant   | Info             | min   | Durée estimée de la charge en cours                  |
| Temps de charge sur prise domestique | Info  | min   | Durée estimée d'une charge sur prise domestique      |
| Temps de charge sur borne | Info             | min   | Durée estimée d'une charge sur borne AC              |
| Temps de charge rapide    | Info             | min   | Durée estimée d'une charge rapide DC                 |
| Début heures creuses      | Info             |       | Heure de début des heures creuses                    |
| Fin heures creuses        | Info             |       | Heure de fin des heures creuses                      |
| Charge programmée         | Info             |       | 1 si la charge programmée est activée                |
| Démarrer la charge        | Action           |       | Démarre la charge                                    |
| Arrêter la charge         | Action           |       | Arrête la charge                                     |
| Démarrer la climatisation | Action           |       | Lance la climatisation pour 15 minutes               |
| Arrêter la climatisation  | Action           |       | Arrête la climatisation                              |
| Température climatisation | Action (curseur) | °C    | Température utilisée au démarrage de la climatisation, de 16 à 28 °C (21 °C par défaut) |
| Fenêtres ouvertes         | Info             |       | 1 si au moins une fenêtre est ouverte ou entrouverte |
| Fermer les fenêtres       | Action           |       | Ferme les 4 fenêtres                                 |
| Ouvrir les fenêtres       | Action           |       | Ouvre les 4 fenêtres                                 |
| Entrouvrir les fenêtres   | Action           |       | Entrouvre les 4 fenêtres (aération)                  |

Les commandes des fenêtres sont propres au modèle Tucson : elles ne sont pas créées sur
les autres véhicules hybrides rechargeables.

> **Climatisation à distance en hiver**
>
> Sur les hybrides rechargeables sans pompe à chaleur, le démarrage de la climatisation
> à distance peut échouer par temps froid : la voiture a besoin du moteur thermique pour
> chauffer et ne confirme pas l'action (alerte *TIMEOUT* dans Jeedom).

## Type de branchement

La commande **Branché sur** indique le type de prise utilisé : *Prise domestique / AC*,
*Charge rapide (DC)* ou *Non branché*.

Cette commande n'existe que sur les véhicules qui utilisent l'ancien protocole de
communication (par exemple le Kia e-Niro). Les véhicules plus récents, qui utilisent le
protocole CCS2, ne remontent que l'état branché / non branché : ils n'ont pas cette
commande, la commande **Branché** suffit.

Le type de prise n'est remonté par le cloud que lorsque la voiture est interrogée en
direct (après une action ou la commande **Rafraîchir**). Les mises à jour toutes les
5 minutes indiquent seulement si le véhicule est branché : la commande conserve alors le
dernier type connu, et repasse à *Non branché* dès que le câble est retiré. Si aucun
type n'a encore été remonté, elle affiche simplement *Branché*.

Selon le véhicule, la commande peut afficher *Inconnu (n)* pour un type de prise non
encore identifié : n'hésitez pas à le signaler sur community.

## Fonctionnement des actions

- Après chaque action, le plugin attend la confirmation de la voiture (jusqu'à une
  minute), puis récupère son état en direct : les commandes info sont donc à jour
  dès la fin de l'action. En cas d'échec, une alerte est affichée dans Jeedom.
- Les actions sont exécutées l'une après l'autre : si vous en lancez plusieurs à la
  suite, elles sont mises en file d'attente.
- Les **limites de charge AC / DC** sont un réglage enregistré directement par le cloud :
  le plugin n'attend pas de confirmation de la voiture et met à jour son état dès que
  le cloud a accepté la demande.
- Le curseur **Température climatisation** ne contacte pas la voiture : il mémorise
  la température qui sera utilisée au prochain démarrage de la climatisation.
- Chaque réveil de la voiture (action ou **Rafraîchir**) sollicite sa batterie 12V et
  compte dans le quota d'appels journalier du constructeur : évitez de l'utiliser à
  intervalle rapproché dans un scénario.

## Code PIN

Certaines actions demandent le code PIN de l'application constructeur. Sans code PIN
(ou avec un code erroné), elles échouent avec l'alerte *PIN verification failed*.

| Action                                   | Ancien protocole (ex. Kia e-Niro) | Protocole CCS2 (véhicules récents) |
|------------------------------------------|-----------------------------------|------------------------------------|
| Démarrer / arrêter la charge             | Sans PIN                          | PIN requis                         |
| Verrouiller / déverrouiller              | Sans PIN                          | PIN requis                         |
| Démarrer / arrêter la climatisation      | Sans PIN                          | PIN requis                         |
| Fermer / ouvrir / entrouvrir les fenêtres | PIN requis                        | PIN requis                         |
| Limites de charge AC / DC                | Sans PIN                          | Sans PIN                           |
| Rafraîchir                               | Sans PIN                          | Sans PIN                           |

Après avoir saisi ou modifié le code PIN, redémarrez le démon pour qu'il soit pris en
compte.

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
