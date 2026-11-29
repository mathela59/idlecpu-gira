---
id: GIRA-3
type: story
title: 'Moteur : boucle de tick à pas fixe 100 ms et grands nombres'
status: todo
parent: GIRA-1
priority: highest
points: 5.0
created: '2026-11-29T19:23:06+00:00'
updated: '2026-11-29T19:23:06+00:00'
labels:
- engine
- mvp
---

# Moteur : boucle de tick à pas fixe 100 ms et grands nombres

État de jeu sérialisable, fonction pure `tick(state)`, boucle à accumulateur (pas fixe 100 ms, rendu découplé via requestAnimationFrame), rattrapage borné des ticks manquants. Choix et intégration de la bibliothèque de grands nombres (`break_infinity.js` pressentie), formatage SI.

## Critères d'acceptation
- Déterminisme : même état + N ticks = même résultat (tests).
- 10 ticks crédités par seconde simulée.
- Formatage : k, M, G, T, P, E, Z, Y puis notation scientifique.

Réf. : GDD §3, §4, §10. Domaine ENGINE.
