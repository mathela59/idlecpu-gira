---
id: GIRA-24
type: story
title: Simulateur d'équilibrage adapté et recalage
status: todo
parent: GIRA-16
priority: medium
points: 5.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-29T23:36:50+00:00'
labels:
- tooling
- eco
- refonte-llm
---

# Simulateur d'équilibrage adapté et recalage

Adapter `make simulate` au nouveau modèle : joueur de référence qui lève le goulot du moment, clics 0 / 3 / 5 par seconde, actions ponctuelles pendant les pics, prestige heuristique. Mesurer les jalons du GDD §16 et la part de requêtes perdues pendant les pics ; recaler les constantes (par remplacement de règles) jusqu'à atteindre les objectifs.

## Critères d'acceptation
- Tableau des jalons avant/après dans le GDD §16.
- Objectifs atteints à 3 clics/s, ou écart justifié.

Réf. : GDD v1.0 §16.
