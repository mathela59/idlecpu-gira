---
id: GIRA-22
type: story
title: Progression hors-ligne en régime établi
status: todo
parent: GIRA-16
priority: medium
points: 3.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-29T23:36:50+00:00'
labels:
- engine
- refonte-llm
---

# Progression hors-ligne en régime établi

Gain hors-ligne = débit en régime établi (demande de base sans bruit ni pic, température à l'équilibre, actions inactives, file inchangée) × durée, plafond 12 h ; recharges des actions qui avancent ; rapport de retour avec tokens, requêtes servies et crédits.

## Critères d'acceptation
- Régime établi calculé de façon cohérente avec le tick (test : un long `advance` sans hasard converge vers le même débit).
- Plafond, durées négatives et seuil de 60 s du rapport conservés.

Réf. : GDD v1.0 §12. Domaine ENGINE.
