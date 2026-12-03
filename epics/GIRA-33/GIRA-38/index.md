---
id: GIRA-38
type: story
title: 'Architecture du modèle choisie au prestige : petit et rapide ou gros et rentable'
status: in-progress
parent: GIRA-33
assignee: matthieu.helary
priority: medium
created: '2026-12-01T14:09:12+00:00'
updated: '2026-12-03T23:54:51+00:00'
labels:
- pres
- eco
---

# Architecture du modèle choisie au prestige : petit et rapide ou gros et rentable
Piste D de l'epic GIRA-33 : **architecture du modèle choisie au prestige** (écartée par
GIRA-30, reprise ici).

- Au nouveau modèle, choisir une architecture : petit modèle (moins de tokens par
  requête, peu de mémoire, prix bas) ou gros modèle (prix élevé, gourmand en mémoire et
  en calcul), éventuellement un modèle intermédiaire ou « mixture of experts ».
- Effet : chaque génération se joue différemment, le goulot dominant change.
- Lien avec GIRA-36 (défis) et GIRA-37 (types de requêtes) à arbitrer en spec.
- Impacts : état sauvegardé, écran Prestige, formule du tick, simulateur.
