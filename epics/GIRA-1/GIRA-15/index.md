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
