# CCC

Application de gestion du championnat CCC (**Cotentin Caps Cup**, du nom de la presqu'île du Cotentin, dans la Manche), avec un site public et un back-office organisateur.

Le socle technique utilise Nuxt 4 et Nitro, PostgreSQL et TypeORM.

Les archives 2012-2026 (le classeur brut et sa reprise vers les entités métier) sont livrées sous la forme d'un dump SQL figé, appliqué par `npm run db:seed:archives` (voir le guide d'exploitation). L'application ne contient aucune donnée fictive : les écrans lisent toujours l'API réelle (ARCH-8).

## Prérequis

- Node.js `22.22.3` ou une version prise en charge par Nuxt, selon la contrainte du champ `engines` dans `packages/web/package.json`.
- npm.
- Une instance PostgreSQL accessible.

## Installation

Le dépôt est un monorepo npm workspaces : la racine (`ccc`) ne porte que des scripts qui délèguent au package `packages/web` (`@ccc/web`, l'application Nuxt). Les commandes `npm run …` se lancent depuis la racine ; `Dockerfile`, `docker/` et `docker-compose.yml` restent à la racine.

```sh
npm ci
cp .env.example .env
```

Renseigner `NUXT_DATABASE_PASSWORD` dans `.env`, à la racine du dépôt. Ne jamais committer ce fichier. Les scripts du package qui en ont besoin le chargent explicitement : `npm run dev` (`nuxt dev --dotenv ../../.env`) et les scripts `db:migration:*`, `user:*`, `db:seed:archives` (`DOTENV_CONFIG_PATH=../../.env`). Un `.env` absent ne fait échouer aucun script (CI, image Docker).

## Développement

```sh
npm run dev
```

Tests : `npm run test:run` (unitaires), e2e Playwright (voir le guide d'exploitation).

## Documentation

Specs, API, décisions, roadmap et guide d'exploitation et de déploiement (variables, Coolify, `ccc-ops`, migrations, tests e2e) : la doc du projet (coffre Obsidian, dossier `CCC`, note « Exploitation et déploiement »).
