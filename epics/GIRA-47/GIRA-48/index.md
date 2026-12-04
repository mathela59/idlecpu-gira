---
id: GIRA-48
type: story
title: Design v2 — ranger la référence design dans docs/design et supprimer le doublon
  idlecpu-design/
status: in-progress
parent: GIRA-47
assignee: matthieu.helary
priority: low
points: 1.0
created: '2026-12-04T16:14:50+00:00'
updated: '2026-12-04T17:38:12+00:00'
labels:
- ui
---

# Design v2 — ranger la référence design dans docs/design et supprimer le doublon idlecpu-design/
La référence visuelle (README-DESIGN.md, INTEGRATION.md, tokens.*, components/, maquettes/)
est à la racine du dépôt **et** en double dans `idlecpu-design/` (contenu identique).
La regrouper sous `docs/design/` (référence, pas du code exécuté), supprimer le doublon,
la référencer depuis `_docs/architecture/design-system.md`.

- Aucun code applicatif. Prérequis des autres stories de l'épique.
