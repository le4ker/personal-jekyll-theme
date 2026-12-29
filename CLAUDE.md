# CLAUDE.md

Ce fichier guide Claude (et tout contributeur) lorsqu'il travaille dans ce dépôt.

## Le projet

Site personnel / CV en ligne d'Emmanuel Enkirche, publié sur GitHub Pages et servi
sous le domaine personnalisé `www.enkirche.fr` (fichier `CNAME`).

C'est un fork du thème Jekyll **{ Personal }** (le4ker/personal-jekyll-theme, v10.x),
traduit en français et débarrassé de ses contenus de démonstration.

Langue du site : **français** (`lang: "fr"`). Tout contenu visible doit être rédigé
en français.

## Stack

- Jekyll 4.4.1, Ruby 3.4 (`.ruby-version`, lu aussi par les workflows)
- Sass compilé par Dart Sass (`sass-embedded`) : utiliser `@use`, pas `@import`
- Plugins : `jekyll-paginate`, `jekyll-spaceship` (Mermaid, tableaux enrichis)
- Bootstrap + SCSS (`_sass/`, `css/`), coloration syntaxique `everforest`
- Commentaires Cusdis (`cusdis-app-id` dans `_config.yml`)

## Commandes

```shell
# Docker (recommandé, aucune install Ruby locale)
docker-compose up --build          # http://localhost:4000

# Ruby natif
bundle install
bundle exec jekyll serve --watch --livereload
bundle exec jekyll build           # génère _site/

# Nouvel article (crée _posts/AAAA-MM-JJ-<slug>.md avec le front matter)
ruby bin/new_post.rb <slug>

# Pages de tags / catégories manquantes (à lancer après ajout d'articles)
ruby bin/generate_tags.rb
ruby bin/generate_categories.rb
```

Il n'y a pas de suite de tests. La vérification consiste à lancer `jekyll build`
sans erreur, puis à relire la page générée.

## Où se trouve quoi

| Élément à modifier                                   | Fichier                                       |
| ---------------------------------------------------- | --------------------------------------------- |
| Titre, description, citation d'accueil, portrait     | `_config.yml` (`title`, `description`, `quote`, `me-img`) |
| Parcours professionnel (frise chronologique)         | `_config.yml` → `events` (du plus récent au plus ancien) |
| Texte de présentation (« À propos », bas d'article) | `_config.yml` → `author_blurb`                |
| Réseaux sociaux                                      | `_config.yml` → `social`                      |
| Lien de soutien (articles avec `soutien: true`)      | `_config.yml` → `soutien-url`, `_includes/soutien.html` |
| Formulaire de contact (identifiant Formspree)        | `_config.yml` → `formspree-id`                |
| Image d'aperçu des partages (LinkedIn…), 1200 × 630  | `_config.yml` → `og-image`, `img/apercu-partage.jpg` |
| Sections affichées sur l'accueil et libellés du menu | `_config.yml` → `pages_list`                  |
| Gabarits HTML des sections                           | `_includes/` (about, timeline, contact…)      |
| Mise en page                                         | `_layouts/`                                   |
| Styles, thème clair/sombre                           | `_sass/`, `css/grayscale.scss`                |
| Articles de blog                                     | `_posts/`                                     |
| Images de la frise                                   | `img/timeline/`                               |

Front matter attendu pour un article :

```yaml
---
layout: post
section-type: post
has-comments: true
title: Titre
category: categorie
tags: ["tag1", "tag2"]
---
```

Chaque catégorie et chaque tag doit avoir sa page dans `categories/` et `tags/`
(créée par les scripts `bin/`), sinon le lien est cassé.

## Déploiement et branches

- Branche unique : **`master`**. Un push sur `master` déclenche
  `.github/workflows/jekyll.yml`, qui construit et **publie immédiatement** le site.
- `ci.yml` construit le site et vérifie les liens internes (htmlproofer) sur les
  pull requests vers `master`.
- Messages de commit au format Conventional Commits (`feat:`, `fix:`, `docs:`…).
  Le hook se configure avec `sh .githooks/setup.sh`.

## Points d'attention

- Tout fichier sans front matter non listé dans `exclude` (`_config.yml`) est
  copié tel quel dans le site publié. Ajouter à `exclude` tout nouveau fichier
  interne (notes, docs, scripts).
- La clé `À propos` de `pages_list` est aussi lue par `_includes/header.html`
  (lien du portrait) : renommer les deux ensemble.
- Articles : catégorie `Projets` pour les présentations de projets ; tags en
  minuscules, sans accent ni espace (ils servent de nom de fichier). Lancer les
  scripts `bin/` après chaque nouvel article, et ne publier un article qu'après
  relecture par le propriétaire (il paraît sous son nom).
- `background-img` (`_config.yml`) est la photo de fond de l'en-tête de l'accueil,
  passée à la CSS par la variable `--intro-img` (`_includes/header.html`). Un voile
  (`--intro-voile-*`, clair et sombre) garde le menu et la citation lisibles.
  Supprimer la clé pour revenir à un fond uni.
- Contact : aucune adresse e-mail n'est publiée. Avec `formspree-id` renseigné,
  `_includes/contact.html` affiche un formulaire Formspree ; sinon il renvoie vers
  le lien LinkedIn de `social`. Ne pas remettre d'adresse en clair sur le site.
- Dates : toujours passer par `{% include date-fr.html date=... %}`, jamais
  `date_to_string` (mois en anglais).
- Balises d'aperçu (Open Graph) dans `_includes/head.html` : un article peut
  définir `description:` dans son front matter, sinon l'extrait est utilisé.
- Les workflows tournent sur `ubuntu-24.04` (et non `ubuntu-latest`) pour éviter
  qu'un changement d'image GitHub ne casse le déploiement. Le monter quand GitHub
  annoncera le retrait de cette image.
- Dependabot (`.github/dependabot.yml`) ouvre chaque mois une pull request pour
  les gems, une pour les actions GitHub et, au besoin, une pour l'image Docker.
  Rien n'est fusionné automatiquement : vérifier que la CI est verte avant de
  fusionner. Les montées de version de Ruby restent manuelles.
- Thème d'origine (le4ker/personal-jekyll-theme) : ne jamais fusionner sa branche
  ni utiliser « Sync fork » (risque d'effacer le site). Reprendre ses changements
  utiles un par un. Point de départ du fork : 2 mars 2026 (commit `74d4372`),
  version 10.5.0 comparée le 27 décembre 2026 : rien à reprendre.
- `Gemfile.lock` couvre Linux et macOS (Intel et ARM). Après une modification du
  `Gemfile`, le régénérer avec `bundle lock` et le committer.
- `jekyll-spaceship` n'est plus maintenu (dernière version en 2021) ; il a besoin
  de la gem `ostruct`, déclarée explicitement dans le `Gemfile`.
- Conserver les en-têtes de copyright du thème dans `_includes/` et le fichier
  `LICENSE` (Apache 2.0).
