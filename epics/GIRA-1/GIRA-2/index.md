---
id: GIRA-2
type: story
title: 'Socle technique : Svelte + Vite + TS, Vitest, Makefile'
status: todo
parent: GIRA-1
assignee: matthieu.helary
priority: highest
points: 3.0
created: '2026-11-29T19:23:06+00:00'
updated: '2026-11-29T19:23:50+00:00'
labels:
- socle
- enabler
- mvp
---

# Socle technique : Svelte + Vite + TS, Vitest, Makefile

Mettre en place le projet : Vite + Svelte + TypeScript strict, Vitest, lint (ESLint + Prettier), arborescence `src/engine`, `src/ui`, `src/platform`. Makefile avec la cible `exec` (préfixe `make exec --` déclaré dans `_docs/sdd-config.md`) et les cibles `install`, `dev`, `build`, `test`, `lint`.

## Critères d'acceptation
- `make exec -- npm test` et `make exec -- npm run lint` passent sur le squelette.
- `make dev` lance l'app vide dans le navigateur.
- Le moteur (`src/engine`) n'importe ni Svelte ni le DOM (règle de lint).

Réf. : `_docs/architecture/system-architecture.md`.