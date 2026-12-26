---
layout: post
section-type: post
has-comments: true
title: "Phanélie : apprendre la photo en manipulant"
description: "Une application Android gratuite, sans compte ni publicité, pour apprendre à se servir de son reflex : exposition, netteté, lumière, couleur, composition et développement."
date: 2026-12-20 20:00:00 +0100
category: Projets
tags: ["flutter", "android", "photographie", "spiphoto", "open-source"]
---

Ouverture, vitesse, ISO, profondeur de champ, balance des blancs… Les notions de
base de la photo s'expliquent bien sur le papier, mais on les comprend vraiment en
les voyant agir sur une image. C'est l'idée de **Phanélie**, une application
Android que je développe bénévolement pour l'association photo
[SPIPHOTO](https://www.spiphoto.fr) : chaque notion **se manipule plutôt qu'elle
ne se lit**, avec des curseurs, des simulations, des avant / après et de petits
défis.

## Treize outils, en trois rubriques

**Comprendre**
- **Exposition** : le triangle ouverture, vitesse, ISO, avec un filtre ND. En mode
  « Équivalence », on verrouille un réglage, on en change un deuxième, et le
  troisième s'ajuste pour garder la même exposition.
- **Profondeur de champ** : selon le format, la focale, l'ouverture et la
  distance, la zone nette, l'hyperfocale et un mode macro.
- **Capteurs et focales** : focale équivalente, angle de champ et flou selon la
  taille du capteur, jusqu'aux objectifs du téléphone.
- **Balance des blancs** : la lumière de la scène, compensée ou non par le
  réglage de l'appareil, avec un mode défi et une pipette.

**Sur le terrain**
- **Heure dorée et heure bleue** : pour un lieu et une date, les créneaux, le
  lever, le coucher et la direction du soleil.
- **Cadrage et composition** : un recadreur, des avant / après et le jeu
  « Où regarde-t-on ? ».
- **Collimateurs et mise au point** : où l'autofocus fait le point. On choisit le
  collimateur et on voit quel plan devient net, on suit un sujet en mouvement, et
  un défi propose de trouver le bon collimateur sur trois photos.
- **Mesure de la lumière** : comment l'appareil mesure la lumière. On choisit où
  mesurer, on mémorise l'exposition, on corrige, puis on s'entraîne sur trois
  photos.
- **Prise de vue** : on prend une vraie photo, puis l'application y simule les
  réglages choisis : le flou de l'arrière-plan selon l'ouverture, le flou de
  bougé selon la vitesse, le grain selon les ISO.

**Post-production**
- **Du capteur à l'image** : du photosite au fichier, en six pages, sur un extrait
  agrandi de l'image.
- **La compression JPEG** : une photo trop sombre, éclaircie depuis le RAW et
  depuis de vrais JPEG plus ou moins compressés, pour voir ce que la compression
  fait perdre.
- **Développer un RAW** : les huit étapes de la chaîne de développement, chacune
  avec son avant / après et son histogramme, puis un développement libre.
- **Retouches élémentaires** : correcteur de taches, pinceau, filtre dégradé.

S'y ajoutent **neuf fiches par sujet** (portrait, paysage, sport, animaux, macro,
nuit et étoiles, architecture, rue, filé et pose longue). Chacune donne les
réglages de départ et les pièges à éviter, et ouvre les outils avec ces réglages.
Un **parcours « Premiers pas »** guide le débutant en étapes et en petits quiz, en
version reflex ou téléphone.

## Respectueuse de ses utilisateurs

- **Sans compte, sans publicité**, et sans statistique d'usage.
- L'application Android fonctionne **hors ligne**. Le réseau ne sert qu'à deux
  choses : chercher une commune pour l'heure dorée
  (via la Géoplateforme de l'IGN) et télécharger une fois le modèle de détourage
  de l'outil Prise de vue. L'analyse des photos se fait sur le téléphone.
- **Accessible** : compatible avec TalkBack et la taille de texte du système,
  avec des zones tactiles assez grandes, et aucune information donnée par la
  seule couleur.
- Un thème jour et un thème nuit.

## Sous le capot

Phanélie est écrite en **Flutter**. Tous les calculs (exposition, optique, course
du soleil, couleur, traitement d'image) sont en Dart pur, séparés de l'interface,
et **testés avant d'être branchés sur les écrans** : le projet compte plus de
1 500 tests automatisés. Les traitements d'image lourds tournent en
arrière-plan pour ne pas figer l'application, et une partie des outils reprend le
code de l'[application SPIPHOTO]({% post_url 2026-12-04-application-mobile-spiphoto %}).

Le même code se compile aussi pour le **navigateur** : une version web est à
l'essai. Elle a quelques limites (la Prise de vue et la boussole restent
réservées au téléphone, et il faut une connexion pour la charger).

Tous les textes de l'interface sont rangés à part du code, pour préparer des
traductions. Un test affiche chaque écran dans une langue fictive aux mots 40 %
plus longs, en grand texte, pour vérifier qu'aucun libellé ne sera coupé une fois
traduit. Pour l'instant, l'application existe en français.

Le projet a démarré le 16 décembre 2026. Chaque évolution est développée sur sa
propre branche, puis intégrée par une pull request. Une revue de code, outil par
outil, a ensuite donné lieu à une longue série de corrections.

## Où en est le projet

Phanélie est **en développement** et n'est pas encore publiée sur le Play Store.
Une **version de test** pour Android (la 1.1.3) est téléchargeable dans les
[versions publiées sur GitHub](https://github.com/manubarnum/phanelie/releases).

Le code est libre, sous licence MIT. Les photos d'illustration viennent du
domaine public, sauf trois photos des fiches, sous licence Unsplash. Pour suivre
le projet, signaler un bug ou proposer une idée :
[manubarnum/phanelie](https://github.com/manubarnum/phanelie).

*Mis à jour le 26 décembre 2026 : trois nouveaux outils (Collimateurs et mise au
point, Mesure de la lumière, La compression JPEG), une version web à l'essai, des
textes prêts à être traduits et une version de test téléchargeable.*
