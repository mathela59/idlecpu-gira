---
id: GIRA-49
type: story
title: 'Design v2 — tokens : palette par ressource (flow-*), fonds bg-000…300, polices
  Chakra Petch / IBM Plex Sans / JetBrains Mono embarquées'
status: in-progress
parent: GIRA-47
assignee: matthieu.helary
priority: high
points: 3.0
created: '2026-12-04T16:14:50+00:00'
updated: '2026-12-04T17:46:13+00:00'
labels:
- ui
---

# Design v2 — tokens : palette par ressource (flow-*), fonds bg-000…300, polices Chakra Petch / IBM Plex Sans / JetBrains Mono embarquées
Brancher les tokens du design v2 (`docs/design/tokens.json`) **dans** `src/ui/theme/tokens.css`
existant (nommage `--color-*`, rem) plutôt que d'importer `tokens.css` tel quel :
le test `scripts/design-tokens.test.ts` et les contrastes [BR-UI-WCAG-CONTRAST] restent la garde.

- Fonds bg-000…300, `line` / `line-control`, `ink*`, `primary*` (remap de `--color-accent*`).
- Couleurs par ressource : `flow-demand`, `flow-compute`, `flow-revenue`, `flow-memory`,
  `flow-energy`, `flow-cold` (+ `-soft`) ; `danger` réservé au goulot et à la surchauffe.
- Lueurs `glow-primary/revenue/danger`, ombre `shadow-panel`, rayons v2, durées
  `--dur-*`, `--ease-spring`, `--flow-speed`.
- Polices Chakra Petch, IBM Plex Sans, JetBrains Mono **auto-hébergées** (woff2 dans le
  bundle, précachées par le service worker) : hors ligne obligatoire (PWA, GIRA-13).
- À conserver hors design v2 : cuivre (prestige), warning, info, focus, kind-*.
- Grille de points `.ic-grid-bg` en remplacement des pistes de fond.
- Hors périmètre : logique de jeu.
