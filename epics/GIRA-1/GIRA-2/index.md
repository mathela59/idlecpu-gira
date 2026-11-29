---
id: GIRA-2
type: story
title: 'Socle technique : Svelte + Vite + TS, Vitest, Makefile'
status: in-progress
parent: GIRA-1
assignee: matthieu.helary
priority: highest
points: 3.0
created: '2026-11-29T19:23:06+00:00'
updated: '2026-11-29T19:58:12+00:00'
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
## Conception retenue (2026-11-29)

Spec : `_docs/specs/feat-GIRA-2-ticket.md` — branche `feat/GIRA-2-socle-technique`.

- Svelte 5 + Vite en application monopage. SvelteKit est écarté : un seul écran, pas de routage ni de rendu serveur.
- TypeScript strict, Vitest, ESLint (configuration plate) + Prettier, svelte-check.
- Isolation du moteur : `no-restricted-imports` et `no-restricted-globals` sur `src/engine`, et `tsconfig.engine.json` sans `DOM`.
- Makefile : `help`, `install`, `dev`, `build`, `preview`, `test`, `lint`, `format`, `typecheck`, `check`, et `exec --`, qui relaie les appels du plugin SDD et s'exécute sur l'hôte.
- Relais `scripts/vitest-run.mjs` : traduit `--findRelatedTests` (option Jest utilisée par le plugin) en `vitest related`.
- Grands nombres reportés à GIRA-3.
- Risque : `make exec` fait passer les arguments par les objectifs de make (pas d'espaces dans les arguments). Repli possible vers un préfixe `./run`.