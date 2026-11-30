---
id: GIRA-19
type: story
title: 'Infrastructure : mémoire, énergie, chaleur et goulot d''étranglement'
status: done
parent: GIRA-16
assignee: matthieu.helary
priority: high
points: 8.0
created: '2026-11-29T23:36:49+00:00'
updated: '2026-11-30T08:32:31+00:00'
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

Spec : `_docs/specs/archives/feat-GIRA-19-ticket.md` · Branche : `feat/GIRA-19-infra-constraints`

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
- 16 règles créées : 12 `[BR-INFRA-…]`, `[BR-LOAD-QUEUE-SERVE-LOCAL]`,
  `[BR-ENGINE-OFFLINE-STEADY]`, `[BR-PRES-RESET-THERMAL]`, `[BR-SAVE-FORMAT-THERMAL]`
  (les trois règles de GIRA-18 qu'elles remplacent sont passées au statut `retiré`).

## Résumé de livraison

Branche `feat/GIRA-19-infra-constraints`, à jour de `main` (GIRA-18 fusionné dans la
branche), prête à fusionner. Pas de MR (dépôt local) : revue différée.

### Exigences réalisées

- **Formule de tick du GDD §10** : `calcul = nominal × bridage`, `plafond énergie =
  calcul × facteur d'énergie`, `plafond mémoire = mémoire / 2 Go × 25 tok/s`, `débit
  local = min` des trois, service de la file au débit local, puissance et chaleur du
  débit servi, température mise à jour après le service. Testée cas par cas : un cas par
  goulot (Demande, Calcul, Mémoire, Énergie, Chaleur) avec débit, tokens, crédits et
  température attendus.
- **Rien ne casse** : pénurie d'énergie et bridage réduisent le débit au prorata ; le
  bridage ne descend jamais sous 20 % ; l'énergie consommée ne dépasse jamais l'énergie
  disponible ; la température reste entre 25 et 120 °C (test d'invariants sur 2 000
  états).
- **Goulot réellement limitant** : test de propriété sur 4 000 états — relâcher la seule
  contrainte nommée augmente toujours le débit (il a révélé et fait corriger le cas
  « sans GPU mais chaud »).
- **Régime établi** (point fixe unique de la température) exposé (`steadyReport`,
  `steadyThroughput`) et utilisé par le gain hors-ligne.
- **État** : un seul champ ajouté, `temperature` (nombre) ; sauvegarde **v8**, migration
  v7 → v8 (25 °C), chaîne v6 → v7 → v8 testée ; 25 °C au prestige.
- **UI** : indicateur de goulot dans l'en-tête (tous les écrans), jauges énergie /
  température (repère du seuil de bridage) / mémoire sous l'en-tête, effet d'un
  exemplaire sur chaque niveau (« +160 tok/s · +1,50 kW »), rappel de la contrainte dans
  la synthèse des lignes Mémoire, Énergie, Refroidissement ; composant de kit `Gauge`,
  ton `warning` de `Badge` ; FR / EN, aucun texte ni valeur visuelle en dur.
- **Équilibrage** : aucune valeur du GDD modifiée ; premier goulot autre que Demande ou
  Calcul à 4,8 / 3,4 / 3,4 min (0 / 3 / 5 clics/s) ; le joueur qui lève les goulots n'est
  bridé que 0 à 3 % du temps sur les 15 premières minutes.
- **Vérifications** : `make check` vert (699 tests), `make ui-audit` et `make pwa-audit`
  PASS, audit des identifiants vert (140 définitions), revue de cohérence par un agent
  isolé PASS.

### Règles métier

| Règle | Nature | Lien |
|-------|--------|------|
| `[BR-INFRA-MEMORY-CAP]` | créée | — |
| `[BR-INFRA-POWER-BUDGET]` | créée | étend `[BR-ECO-LINE-TOTAL]` |
| `[BR-INFRA-GPU-POWER-DRAW]` | créée | étend `[BR-INFRA-POWER-BUDGET]` |
| `[BR-INFRA-HEAT-EQUILIBRIUM]` | créée | — |
| `[BR-INFRA-TEMPERATURE-INERTIA]` | créée | étend `[BR-ENGINE-TICK-REVENUE]` |
| `[BR-INFRA-THERMAL-THROTTLE]` | créée | — |
| `[BR-INFRA-THROUGHPUT-CAPS]` | créée | — |
| `[BR-INFRA-BOTTLENECK-PICK]` | créée | étend `[BR-INFRA-THROUGHPUT-CAPS]` |
| `[BR-INFRA-STEADY-STATE]` | créée | — |
| `[BR-INFRA-GAUGE-DISPLAY]` | créée | — |
| `[BR-INFRA-BOTTLENECK-SHOWN]` | créée | étend `[BR-INFRA-BOTTLENECK-PICK]` |
| `[BR-INFRA-PURCHASE-EFFECT]` | créée | — |
| `[BR-LOAD-QUEUE-SERVE-LOCAL]` | créée | remplace `[BR-LOAD-QUEUE-SERVE]` (GIRA-18, retirée) ; étend `[BR-INFRA-THROUGHPUT-CAPS]` |
| `[BR-ENGINE-OFFLINE-STEADY]` | créée | remplace `[BR-ENGINE-OFFLINE-BASE-RATE]` (GIRA-18, retirée) ; étend `[BR-INFRA-STEADY-STATE]` |
| `[BR-PRES-RESET-THERMAL]` | créée | étend `[BR-PRES-RESET-INFRA]` |
| `[BR-SAVE-FORMAT-THERMAL]` | créée | remplace `[BR-SAVE-FORMAT-LOAD]` (GIRA-18, retirée) ; étend `[BR-SAVE-FORMAT-VERSION]` |
| `[BR-LOAD-QUEUE-OVERFLOW]`, `[BR-LOAD-QUEUE-EXPIRE]` | inchangées | lien « étend » re-pointé vers `[BR-LOAD-QUEUE-SERVE-LOCAL]` |

### Points à revoir par le développeur

- `[BR-ECO-LINE-TOTAL]` reste active avec une phrase datée (« la consommation n'agit
  pas encore sur le débit (GIRA-19) ») : étendue par `[BR-INFRA-POWER-BUDGET]` plutôt
  que remplacée (ses formules restent exactes).
- Borne de température à 120 °C et puissance consommée bornée par l'énergie disponible :
  précisions ajoutées au GDD §9.
- Le gain hors-ligne utilise déjà le débit en régime établi ; la température n'est pas
  modifiée par une absence (GIRA-22).
- Jauges placées sous l'en-tête (dans le flux sur mobile) en attendant le tableau de
  bord (GIRA-23).