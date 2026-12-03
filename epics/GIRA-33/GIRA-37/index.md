---
id: GIRA-37
type: story
title: 'Types de requêtes : chat, long contexte, batch — un mix qui déplace le goulot'
status: in-progress
parent: GIRA-33
assignee: matthieu.helary
priority: medium
created: '2026-12-01T14:09:12+00:00'
updated: '2026-12-03T23:51:50+00:00'
labels:
- load
- eco
---

# Types de requêtes : chat, long contexte, batch — un mix qui déplace le goulot
Piste B de l'epic GIRA-33 : **plusieurs types de requêtes**.

- Chat court (peu de tokens, latence), long contexte (mémoire), batch (beaucoup de
  tokens, patient, moins payé). Chaque type pèse différemment sur le calcul, la mémoire
  et la file.
- Le mélange dépend des clients achetés et des contrats : le goulot se déplace selon
  le mix, et la lecture du goulot devient une décision d'achat.
- Gros changement de modèle : demande (§8.1), file (§8.2), formule du tick (§10),
  hors-ligne (§12), schéma de flux, simulateur. Probablement à découper avec `sdd-plan`.
