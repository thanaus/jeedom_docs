---
layout: default
lang: fr_FR
title: Plugin SIA Pro - Changelog (Beta)
description: Changelog beta du plugin SIA Pro
---

# Changelog (Beta)

>**IMPORTANT**
>
>S'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte.

## 28-12-2026
- État de la centrale calculé à partir de l'état de ses secteurs (nouvel état *Armé partiel*)

## 27-12-2026
- Réception des événements SIA DC-09 par le démon (librairie pysiaalarm), quel que soit le compte, sans chiffrement pour le moment
- Création automatique des équipements : une centrale par compte et un secteur par numéro de secteur reçu
- Commandes d'information : état (armé, armé nuit, désarmé, déclenché), code, description, type, type de message et message
- Valeur *Type de message* traduite en français
- Compte et secteur affichés dans la page de l'équipement
- Création des nouvelles commandes sur les équipements existants lors de la mise à jour du plugin
- Installation des dépendances avec la librairie NebzHB/dependance.lib
- Trame de maintien de liaison (NULL) ignorée : elle n'est plus vue comme un test périodique
- Horodatage des trames non contrôlé : une horloge de centrale décalée ne bloque plus les événements
- Documentation : avertissement sur la dépendance à une librairie tierce et sur les centrales qui ne suivent pas strictement la norme
- Documentation : création des équipements et description des commandes

## 20-12-2026
- Première version du plugin (structure, démon, configuration)
- Nouvelle icône du plugin
- Suppression du bouton *Synchroniser*
