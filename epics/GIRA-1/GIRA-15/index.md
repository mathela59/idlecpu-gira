---
id: GIRA-15
type: story
title: Simulateur d'équilibrage
status: in-progress
parent: GIRA-1
assignee: matthieu.helary
priority: low
points: 3.0
created: '2026-11-29T19:23:08+00:00'
updated: '2026-11-29T22:55:41+00:00'
labels:
- tooling
- eco
- mvp
---

# Simulateur d'équilibrage

Script Node qui joue une stratégie gloutonne sur le moteur et mesure les temps des jalons (premier Cœur, premier Serveur, premier prestige…).

## Critères d'acceptation
- Rapport des temps de jalons comparés aux objectifs du GDD §15.
- Lancement via une cible Makefile.
## Conception retenue (2026-11-30)

- Spec : `_docs/specs/feat-GIRA-15-ticket.md` — branche `feat/GIRA-15-balance-simulator`.
- Simulateur Node (`make simulate`) : joueur de référence glouton (attente + amortissement,
  revenu = production + clics), clics 0 / 3 / 5 par seconde passés par `click()`, prestige
  quand la génération double les brevets ; pas de 100 ms, décisions chaque seconde simulée.
- Moteur exécuté par Node via des accroches `module.registerHooks` (extensions `.ts` +
  transpilation `typescript`) : aucune dépendance, moteur inchangé.
- Mesure avant : Serveur 6 min, premier brevet 19 min, 8ᵉ générateur à 1,3 h, brevets par
  millions en 24 h → recalage : coûts des générateurs 3 à 8 × 2^(k−2), unité des brevets
  1e9 → 1e11 (nouvelles règles qui remplacent GENERATOR-TABLE, PATENT-GAIN, PRESTIGE-UNLOCK).

## Résumé de livraison

**GIRA-15 — Simulateur d'équilibrage** (`feat/GIRA-15-balance-simulator` → `main`)

Réalisé :
- `make simulate [HOURS=24]` : joueur de référence glouton sur le vrai moteur (pas de
  100 ms simulé, clics par `click()`), à 0 / 3 / 5 clics/s ; tableau des jalons comparés
  aux cibles du GDD §15, puis tableau des générations (durée, brevets gagnés, plus haut
  générateur) ; code de sortie 1 si un objectif est manqué à 3 clics/s. ~70 s pour 3 × 24 h.
- Exécution Node directe via `scripts/balance/engine-loader.ts` (accroches
  `module.registerHooks` + transpilation `typescript`), sans dépendance ni changement du moteur.
- Tests unitaires (heuristique, notation, prestige, scénario court déterministe, rapport).
- Recalage : coûts des générateurs 3 à 8 × 2^(k−2) ; unité des brevets 1e9 → 1e11.
  Sauvegardes compatibles (constantes seulement).

| Jalon (3 clics/s) | Cible | Avant | Après |
|---|---|---|---|
| Premier Cœur | < 1 min | 48 s | 48 s |
| Premier Serveur | ~10 min | 6,1 min | 10,5 min |
| Premier prestige rentable | 1–2 h | 19 min | 1,37 h |
| 8ᵉ générateur | plusieurs générations | 1,3 h (gén. 4) | 10,5 h (gén. 5) |
| Brevets après 24 h | — | 17,5 M | 128 |

| Règle | Statut | Lien |
|-------|--------|------|
| `[BR-ECO-BALANCE-TARGETS]` | créée | — |
| `[BR-ECO-BALANCE-STRATEGY]` | créée | — |
| `[BR-ECO-GENERATOR-TABLE-TUNED]` | créée | remplace `[BR-ECO-GENERATOR-TABLE]` (retirée) |
| `[BR-PRES-PATENT-GAIN-TUNED]` | créée | remplace `[BR-PRES-PATENT-GAIN]` (retirée) |
| `[BR-PRES-PRESTIGE-UNLOCK-TUNED]` | créée | remplace `[BR-PRES-PRESTIGE-UNLOCK]` (retirée) |
| `[BR-ECO-UPGRADE-TABLE]` | respectée (Cache / Pipeline conservés) | — |
