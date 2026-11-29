---
id: GIRA-6
type: story
title: 'Améliorations : Overclocking, Cache L1/L2/L3, Pipeline'
status: done
parent: GIRA-1
assignee: matthieu.helary
priority: medium
points: 3.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T21:37:45+00:00'
labels:
- eco
- mvp
---

# Améliorations : Overclocking, Cache L1/L2/L3, Pipeline

Achats uniques : Overclocking ×3 par générateur (3 rangs), Cache L1/L2/L3 (bonus de clic), Pipeline ×2 global. Conditions de disponibilité.

## Critères d'acceptation
- Effets intégrés à la formule de production / de clic.
- Améliorations remises à zéro au prestige.

Réf. : GDD §5.3. Domaine ECO.
## Conception retenue (2026-11-29)

Spec : `_docs/specs/feat-GIRA-6-ticket.md` — branche `feat/GIRA-6-ameliorations`.

- 3 familles × 3 rangs : Overclocking (par générateur, ×3/rang, coût coûtBase × 100 / 10 000 / 1 000 000, dès 1 possédé), Cache L1/L2/L3 (clic + 1 %/2 %/3 % cumulés de la production ; 500 / 5e4 / 5e6 cycles ; 50 / 250 / 1 000 clics), Pipeline I/II/III (×2/rang global ; 1e7 / 1e10 / 1e13 ; 1e6 / 1e9 / 1e12 cycles gagnés). Valeurs Cache/Pipeline provisoires (GIRA-15).
- Un rang exige le précédent ; statut possédée / disponible / verrouillée dérivé, jamais stocké.
- `GameState.upgrades = { id: true }` : reset au prestige (GIRA-9) = `{}`.
- Branchement sur `generatorMultiplier` (3^overclock × 2^pipeline) et `clickBonus` (production × taux de cache).
- UI : onglet Améliorations, prochain rang de chaque famille, conditions des verrouillées.
- Règles : `[BR-ECO-UPGRADE-TABLE]`, `-UPGRADE-UNLOCK`, `-UPGRADE-PURCHASE`, `-OVERCLOCK-TRIPLE`, `-PIPELINE-DOUBLE` (étendent `[BR-ECO-PRODUCTION-FORMULA]`), `-CACHE-CLICK-BONUS` (étend `[BR-ECO-CLICK-GAIN]`).

## Résumé de livraison

Spec archivée : `_docs/specs/archives/feat-GIRA-6-ticket.md` — merge local de `feat/GIRA-6-ameliorations` dans `main` (pas de remote, pas de MR ; revue différée, mode autonome).

**Exigences réalisées**
- [x] 30 améliorations (`src/engine/upgrades.ts`) : Overclocking ×3/rang par générateur (coûtBase × 100 / 10 000 / 1 000 000, dès 1 possédé), Cache L1/L2/L3 (+1/+2/+3 % cumulés de la production au clic ; 500 / 5e4 / 5e6 ; 50 / 250 / 1 000 clics), Pipeline I/II/III (×2/rang global ; 1e7 / 1e10 / 1e13 ; 1e6 / 1e9 / 1e12 cycles gagnés).
- [x] Effets intégrés à `generatorMultiplier` (3^overclock × 2^pipeline) et `clickBonus` (production × taux de cache).
- [x] Statuts possédée / disponible / verrouillée (rang précédent requis), achat unique, état inchangé si impossible, cycles gagnés non diminués.
- [x] Remise à zéro au prestige : améliorations isolées dans `GameState.upgrades` (reset = `{}`, testé) ; nouvelle génération à implémenter par GIRA-9.
- [x] Onglet Améliorations (prochain rang par famille, conditions des verrouillées) ; achat de Cache L1 vérifié dans Chrome headless. `make check` vert.

**Règles métier**

| Règle | Statut | Note |
|-------|--------|------|
| `[BR-ECO-UPGRADE-TABLE]` | créée | valeurs Cache/Pipeline provisoires (GIRA-15) |
| `[BR-ECO-UPGRADE-UNLOCK]` | créée | rang précédent requis |
| `[BR-ECO-UPGRADE-PURCHASE]` | créée | reset au prestige (GIRA-9) |
| `[BR-ECO-OVERCLOCK-TRIPLE]` | créée | étend `[BR-ECO-PRODUCTION-FORMULA]` |
| `[BR-ECO-PIPELINE-DOUBLE]` | créée | étend `[BR-ECO-PRODUCTION-FORMULA]` |
| `[BR-ECO-CACHE-CLICK-BONUS]` | créée | étend `[BR-ECO-CLICK-GAIN]`, taux cumulés |