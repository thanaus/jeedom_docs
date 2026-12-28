---
layout: default
lang: fr_FR
title: Plugin Hyundai - Kia Connect Pro - Changelog (Beta)
description: Changelog beta du plugin Hyundai - Kia Connect Pro
---

# Changelog (Beta)

>**IMPORTANT**
>
>S'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte.

## 27-12-2026
- PHEV : suppression de la commande Temps de charge rapide (pas de charge rapide DC sur ces véhicules)

## 26-12-2026
- Commandes propres à un modèle de véhicule, en plus de celles de sa motorisation
- Hyundai Tucson : état des fenêtres et commandes pour fermer, ouvrir ou entrouvrir les fenêtres
- EV et PHEV : temps de charge estimés sur prise domestique, sur borne et en charge rapide
- EV et PHEV : heures de début et de fin des heures creuses
- EV et PHEV : type de branchement (*Branché sur*), conservé entre deux interrogations de la voiture
- Correction : fausse alerte *UNKNOWN* lors du réglage des limites de charge, et mise à jour de l'état relancée tant que la voiture est occupée (*Duplicate request*)
- Configuration : code PIN de l'application, nécessaire pour certaines actions (fenêtres, et la plupart des actions sur les véhicules CCS2)
- Commandes liées au protocole de communication de la voiture : *Branché sur* créée uniquement pour les véhicules utilisant l'ancien protocole (non CCS2)
- Documentation : véhicules testés, liste des commandes par véhicule, type de branchement et limite de la climatisation des PHEV en hiver
- Documentation : avertissement sur la dépendance à une librairie tierce et aux services du constructeur

## 25-12-2026
- EV et PHEV : démarrage et arrêt de la climatisation à distance (15 minutes) avec réglage de la température de consigne (16 à 28 °C, 21 °C par défaut)
- VIN flouté dans la page de l'équipement (visible au survol)

## 24-12-2026
- Commandes d'action : verrouiller, déverrouiller, rafraîchir (réveille la voiture), démarrer et arrêter la charge, limites de charge AC et DC
- Après chaque action, attente de la confirmation de la voiture puis mise à jour de son état en direct ; alerte en cas d'échec
- Actions exécutées l'une après l'autre lorsqu'elles sont lancées à la suite
- Création des nouvelles commandes sur les équipements existants lors de la mise à jour du plugin
- Prise en charge des hybrides rechargeables (PHEV) : batterie, niveau et autonomie carburant, autonomie totale, charge
- Nouvelles informations communes : alerte pression des pneus, coffre, moteur, portes, capot, climatisation et dégivrage
- EV : charge programmée et consommation moyenne sur 30 jours (kWh/100km)
- Installation des dépendances avec la librairie NebzHB/dependance.lib

## 22-12-2026
- Première version du plugin (structure, démon, configuration)
- Correction de sécurité : identifiants du compte protégés au lancement du démon
- Python 3.13 pour l'environnement du démon
- Nouvelle icône du plugin (PNG statique)
- Récupération de l'état des véhicules par le démon : au démarrage puis toutes les 5 minutes
- Création automatique d'un équipement par véhicule, nommé avec le surnom du véhicule, avec ses informations fixes (VIN, modèle, motorisation, date d'immatriculation)
- Suppression du bouton *Synchroniser* : les véhicules sont découverts automatiquement au démarrage du démon
- Principales commandes d'information : verrouillage, kilométrage, batterie 12V, position, dernière mise à jour, batterie, autonomie, charge
