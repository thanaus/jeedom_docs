---
layout: default
lang: fr_FR
title: Plugin CloudSync Pro - Changelog
description: Changelog du plugin CloudSync Pro
---

# Changelog

## 02-01-2026
- Mise à jour du framework Rclone (version 1.72.0)
- Compatibilité Jeedom V4.5 (core)
- Modification de la sévérité du message lors de l'exécution d'une commande
- Actualisation automatique des identifiants (OAuth 2) associés au stockage Google Drive

## 03-03-2023
- Mise à jour du framework Rclone (version 1.57.0)
- Mise à jour du stockage Dropbox (authentification OAuth 2)
- Mise à jour du stockage Google Drive (authentification OAuth 2)
- Intégration du stockage Microsoft OneDrive
- Intégration du stockage pCloud
- Suppression de l'appel à une fonction obsolète (core Jeedom)  
`https://x.x.x.x/core/php/getResource.php?file=plugins/cloudsyncpro/desktop/js/cloudsyncpro.js&md5=7b33d6301ea5304b040541f419f48b21&lang=fr_FR 
Ligne 25
ReferenceError: initCheckBox is not defined`
- Suppression du caractère initial '/' du champ destination des commandes associés à un équipement de type Dropbox  
`error listing: Error in call to API function "files/list_folder": Path root is not supported for sandbox app.`  

## 06-04-2020
- Mise à jour du fichier info.json suite à un bug du core Jeedom (remplacement du tag #language# par fr_FR)  
[https://community.jeedom.com/t/description-plugin-info-json/22513](https://community.jeedom.com/t/description-plugin-info-json/22513)
- Evolution cosmétique (largeur du champ 'Commentaire')
- Ajout du tag V4 dans la définition du plugin (info.json)

## 18-02-2020
- Mise à jour du Market (Jeedom)

## 21-01-2020
- Support de PHP 7.3
- Création du répertoire config si non présent lors de la sauvegarde de l'équipement  
`Unable to write configuration file /var/www/html/plugins/cloudsyncpro/core/config/rclone.conf`
- Compatibilité Jeedom V4

## 24-09-2019
- Version initiale
