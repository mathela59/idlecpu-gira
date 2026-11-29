---
id: GIRA-19
type: story
title: 'Infrastructure : mémoire, énergie, chaleur et goulot d''étranglement'
status: todo
parent: GIRA-16
priority: high
points: 8.0
created: '2026-11-29T23:36:49+00:00'
updated: '2026-11-29T23:36:49+00:00'
labels:
- infra
- refonte-llm
---

# Infrastructure : mémoire, énergie, chaleur et goulot d'étranglement

Plafond mémoire (mémoire par requête, 25 tok/s par requête), énergie disponible/demandée avec priorité au refroidissement, consommation selon l'utilisation (30 % à vide), chaleur, température avec inertie (60 s), bridage thermique au-delà de 80 °C, calcul du débit et du goulot d'étranglement (Demande, Calcul, Mémoire, Énergie, Chaleur). Jauges et indicateur de goulot à l'écran ; effet de chaque achat affiché (ex. « +160 tok/s, +1,5 kW »).

## Critères d'acceptation
- Formule de tick conforme au GDD §10, testée cas par cas (chaque goulot).
- Rien ne casse : bridage et pénurie réduisent le débit au prorata.
- Le goulot affiché est toujours celui qui limite réellement le débit.

Réf. : GDD v1.0 §5.1–5.4, §9, §10. Domaine INFRA.
