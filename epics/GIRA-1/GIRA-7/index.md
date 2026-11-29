---
id: GIRA-7
type: story
title: Sauvegarde locale versionnée, export/import, hard reset
status: todo
parent: GIRA-1
priority: high
points: 3.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T19:23:07+00:00'
labels:
- save
- mvp
---

# Sauvegarde locale versionnée, export/import, hard reset

Interface de stockage (localStorage Web, @capacitor/preferences Android), sauvegarde auto toutes les 30 s et au passage en arrière-plan, format versionné avec migrations, copie de secours, export/import texte, hard reset avec double confirmation.

## Critères d'acceptation
- Une sauvegarde illisible n'écrase jamais la précédente.
- Export puis import restaure exactement l'état.
- Une sauvegarde de version N-1 se charge (test de migration).

Réf. : GDD §11. Domaine SAVE.
