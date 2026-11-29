---
id: GIRA-23
type: story
title: 'Tableau de bord : écran principal et finitions UI'
status: todo
parent: GIRA-16
priority: medium
points: 5.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-29T23:36:50+00:00'
labels:
- ui
- lang
- refonte-llm
---

# Tableau de bord : écran principal et finitions UI

Écran principal en tableau de bord (GDD §15) : crédits et revenus/s, débit, file, jauges énergie / chaleur / mémoire / demande, indicateur de goulot, bandeau de pic, boutons Traiter et actions. Cohérence visuelle des 7 écrans avec le design system, unités traduites (Go/GB), accords singulier/pluriel corrects (ex. « +1 requête », « +364,57 crédits »). Captures 360 px et desktop en FR et EN.

## Critères d'acceptation
- `make ui-audit` vert (pouce, contrastes, clavier).
- Le joueur identifie le goulot en un coup d'œil (indicateur visible sans défilement à 360 px).

Réf. : GDD v1.0 §15. Domaines UI, LANG.
