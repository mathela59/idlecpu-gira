---
id: GIRA-29
type: story
title: Pics de charge plus fréquents (×3) et intensité qui fluctue pendant le pic
status: in-progress
parent: GIRA-28
assignee: matthieu.helary
created: '2026-11-30T12:36:46+00:00'
updated: '2026-11-30T12:37:29+00:00'
labels:
- load
- eco
---

# Pics de charge plus fréquents (×3) et intensité qui fluctue pendant le pic

Demande du développeur : « augmente le taux de pics de charge ; fais varier son intensité ».
Pics trois fois plus fréquents (probabilité 1/100 par seconde au lieu de 1/300, soit
environ un toutes les 1,7 min hors délai de grâce) ; l'intensité ne reste plus plate sur
le plateau du pic : elle fluctue autour de l'amplitude tirée.

## Critères d'acceptation
- Fréquence ×3 ; plateau fluctuant, déterministe (rejouable, pas de nouveau champ sauvegardé).
- `make simulate` vert (jalons, critère des pics) — interaction avec la réputation (GIRA-27).
- Bandeau, schéma de flux et statistiques cohérents ; `make check` et `make ui-audit` verts.

Réf. : [BR-LOAD-PEAK-TRIGGER], [BR-LOAD-PEAK-PROFILE], [BR-LOAD-PEAK-BALANCE]. Domaines LOAD, ECO.
