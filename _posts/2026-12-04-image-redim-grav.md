---
layout: post
section-type: post
has-comments: true
title: "Image Redim : redimensionner ses images à la souris dans Grav 2"
description: "Une extension pour le CMS Grav 2 qui permet de redimensionner une image visuellement dans l'éditeur, sans écrire la syntaxe à la main."
date: 2026-12-04 13:00:00 +0100
category: Projets
tags: ["grav", "javascript", "php", "open-source"]
soutien: true
---

[Grav](https://getgrav.org) est un CMS sans base de données : les pages sont de
simples fichiers Markdown. C'est léger et rapide, mais pour afficher une image
plus petite, il faut écrire soi-même la bonne syntaxe, par exemple
`![photo](photo.jpg?resize=800)`. Pas très pratique quand on rédige.

**Image Redim** ajoute à l'éditeur de Grav 2 ce qui manquait : redimensionner
une image **à la souris**.

## Comment ça marche

Dans l'éditeur, on survole une image : un bouton « Redimensionner » apparaît. Il
ouvre un panneau avec :

- un aperçu de l'image et une poignée à tirer ;
- les champs largeur et hauteur, avec le verrouillage des proportions ;
- le choix de la méthode.

Un clic sur « Appliquer », et l'extension réécrit l'image dans le texte avec les
bons paramètres. Les autres réglages déjà présents (classe CSS, lightbox,
qualité…) sont conservés.

Trois méthodes sont proposées : `resize`, où Grav génère une copie plus légère de
l'image ; `cropResize`, qui la fait tenir dans un cadre sans la déformer ; et
`html`, qui garde l'image d'origine et ajoute seulement sa largeur et sa hauteur.

## Les petits détails qui comptent

- **On ne peut pas agrandir une image au-delà de sa taille d'origine.** Grav ne
  l'agrandirait pas, et le navigateur l'étirerait. À la taille d'origine, les
  paramètres sont simplement retirés.
- **Deux éditeurs pris en charge** : l'éditeur Markdown par défaut d'Admin 2, et
  l'éditeur visuel **Editor Pro**.
- **Le bouton suit l'image** quand on fait défiler la page, sans jamais masquer
  les menus.
- **Bilingue** : l'interface s'affiche dans la langue d'administration de
  l'utilisateur, en anglais ou en français.

## Un peu de technique

L'administration de Grav 2 ne charge pas les scripts des extensions comme
l'ancienne. Image Redim se déclare donc comme un « widget » invisible, chargé
uniquement sur les écrans d'édition des pages. Le script s'accroche ensuite aux
éditeurs présents sur la page.

L'extension est en **version 2.2.1**, sous licence MIT. Elle a déjà profité des
retours d'utilisateurs. Le code est sur GitHub :
[manubarnum/grav-plugin-image-redim](https://github.com/manubarnum/grav-plugin-image-redim).
