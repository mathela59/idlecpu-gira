---
id: GIRA-3
type: story
title: 'Moteur : boucle de tick à pas fixe 100 ms et grands nombres'
status: in-progress
parent: GIRA-1
assignee: matthieu.helary
priority: highest
points: 5.0
created: '2026-11-29T19:23:06+00:00'
updated: '2026-11-29T20:02:00+00:00'
labels:
- engine
- mvp
---

# Moteur : boucle de tick à pas fixe 100 ms et grands nombres

État de jeu sérialisable, fonction pure `tick(state)`, boucle à accumulateur (pas fixe 100 ms, rendu découplé via requestAnimationFrame), rattrapage borné des ticks manquants. Choix et intégration de la bibliothèque de grands nombres (`break_infinity.js` pressentie), formatage SI.

## Critères d'acceptation
- Déterminisme : même état + N ticks = même résultat (tests).
- 10 ticks crédités par seconde simulée.
- Formatage : k, M, G, T, P, E, Z, Y puis notation scientifique.

Réf. : GDD §3, §4, §10. Domaine ENGINE.
## Conception retenue (2026-11-29)

- Spec : `_docs/specs/feat-GIRA-3-ticket.md` — branche `feat/GIRA-3-tick-grands-nombres`.
- Grands nombres : `break_infinity.js` 2.2.0 (≈4 ko gzip, rapide, plage ~1e9e15 largement suffisante), encapsulée dans `src/engine/bignum.ts` (seul import autorisé, lint). Écarté : `break_eternity.js` (plus lourd et lent, puissance inutile).
- Moteur pur : `GameState { version, cycles, tickCount }` extensible, `tick(state)` crédite `production/s × 0,1`, `advance(state, elapsedMs, accumulatorMs)` à pas fixe 100 ms, rattrapage plafonné à 5 s (excédent `overflowMs` rendu pour GIRA-8). Production injectable (`EngineOptions.production`), `productionPerSecond` = 0 jusqu'à GIRA-4.
- Formatage `formatNumber` : k…Y (2 décimales tronquées) puis scientifique dès 1e27, séparateur décimal paramétrable (`,` par défaut, GIRA-11).
- Horloge navigateur `src/platform/frame-loop.ts` (rAF + performance.now, dépendances injectables) ; écran de démo avec production fictive.
- Règles créées : `[BR-ENGINE-TICK-STEP]`, `[BR-ENGINE-TICK-CREDIT]`, `[BR-ENGINE-CATCHUP-CAP]`, `[BR-ENGINE-DETERMINISM]`, `[BR-ENGINE-FORMAT-PREFIX]`.
