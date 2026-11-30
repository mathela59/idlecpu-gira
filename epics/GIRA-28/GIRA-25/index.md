---
id: GIRA-25
type: story
title: Schéma de flux — particules animées pilotées par la demande
status: in-progress
parent: GIRA-28
assignee: matthieu.helary
created: '2026-11-30T11:12:32+00:00'
updated: '2026-11-30T11:17:56+00:00'
labels:
- ui
- animation
---

# Schéma de flux — particules animées pilotées par la demande

Remplacer le pointillé régulier des conduites du schéma de flux (`FlowDiagram`, GIRA-23)
par des particules animées en canvas qui suivent la ligne entre deux étapes
(demande → file → GPU → crédits). La densité des points suit le volume (demande en
entrée, débit en sortie) ; leur taille et leur couleur changent pendant un pic. Les
requêtes perdues (débordement / expiration de la file) se voient comme des points qui
décrochent et tombent en rouge, en proportion du taux de pertes (remplace les deux
gouttes actuelles du réservoir plein).

## Critères d'acceptation
- Rendu en canvas.
- Mouvement réduit : figé, toutes les valeurs restent écrites [BR-UI-REDUCED-MOTION].
- Nouvelle règle qui remplace [BR-UI-LIVE-MOTION] (contrainte transform / opacity
  incompatible avec le canvas).
- Performance correcte sur mobile 360 px ; aucun surcoût quand l'onglet est caché.

Réf. : GIRA-23 (schéma de flux), [BR-LOAD-FLOW-DIAGRAM]. Domaines UI, LOAD.