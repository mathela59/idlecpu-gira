---
id: GIRA-19
type: story
title: 'Infrastructure : mémoire, énergie, chaleur et goulot d''étranglement'
status: in-progress
parent: GIRA-16
assignee: matthieu.helary
priority: high
points: 8.0
created: '2026-11-29T23:36:49+00:00'
updated: '2026-11-30T00:48:40+00:00'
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
## Conception retenue (2026-11-30)

Spec : `_docs/specs/feat-GIRA-19-ticket.md` · Branche : `feat/GIRA-19-infra-constraints`

- **Module INFRA pur** (`src/engine/infrastructure.ts`) en deux étages : capacités
  dérivées des équipements (calcul nominal, plafond mémoire, bilan d'énergie avec
  refroidissement servi d'abord, évacuation effective), puis résolution pour une
  température et des **tokens à servir** donnés (plafonds, débit, goulot, utilisation,
  puissance, chaleur, température d'équilibre). Les tokens à servir sont une entrée :
  demande de base × 200 aujourd'hui, la file de GIRA-18 après fusion.
- **Circularité utilisation ↔ énergie** : ordre du GDD §10 — facteur d'énergie calculé
  avant le service sur le besoin à pleine charge, puissance consommée (donc chaleur)
  calculée après, bornée par l'énergie restante.
- **Température** : seul champ ajouté à l'état (nombre, 25 à 120 °C, inertie exacte de
  60 s, 25 °C au prestige) → sauvegarde **v8** (v7 = GIRA-18). Puissance, chaleur et
  goulot sont dérivés, jamais stockés.
- **Goulot** : comparaison des plafonds dans un ordre fixe ; testé cas par cas et par
  une propriété (relâcher la contrainte nommée augmente le débit).
- **Régime établi** (point fixe unique de la température) exposé et branché sur le gain
  hors-ligne en attendant GIRA-22.
- **UI** : indicateur de goulot dans l'en-tête (toujours visible), trois jauges
  (énergie, température avec seuil de bridage, mémoire) sous l'en-tête, effet d'un
  exemplaire sur chaque niveau ; nouveau composant de kit `Gauge`.
- Écarté : étendre `throughput.ts` (mélange ECO / INFRA, dépendance circulaire) ;
  stocker puissance ou goulot dans l'état (données dérivées).
- 14 règles à créer : 12 `[BR-INFRA-…]`, `[BR-PRES-RESET-THERMAL]`,
  `[BR-SAVE-FORMAT-THERMAL]` ; `[BR-ECO-THROUGHPUT-INTERIM]` remplacée.
