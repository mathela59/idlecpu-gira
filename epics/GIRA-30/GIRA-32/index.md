---
id: GIRA-32
type: story
title: 'Contrats clients : objectifs à durée limitée, acceptés ou refusés'
status: in-progress
parent: GIRA-30
assignee: matthieu.helary
created: '2026-11-30T13:19:51+00:00'
updated: '2026-11-30T14:17:41+00:00'
labels:
- load
- eco
---

# Contrats clients : objectifs à durée limitée, acceptés ou refusés
Entre deux pics de charge, un client propose de temps en temps un **contrat** à durée
limitée (ex. « 3 000 requêtes servies en 4 min, moins de 5 % de pertes »), que le joueur
accepte ou refuse. Réussi → prime de crédits ou de réputation ; raté → pénalité de
réputation.

- Aléatoire et non daté : pas un « événement temporaire scénarisé » (GDD §17).
- Crée des moments actifs choisis par le joueur, pas seulement subis.
- Impacts attendus : état sauvegardé, proposition et suivi à l'écran, règles LOAD/ECO,
  recalage au simulateur. À traiter après GIRA-31.
