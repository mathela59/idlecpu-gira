---
id: GIRA-5
type: story
title: Clic actif « Calculer »
status: done
parent: GIRA-1
assignee: matthieu.helary
priority: medium
points: 2.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T21:32:03+00:00'
labels:
- eco
- mvp
---

# Clic actif « Calculer »

Bouton Calculer : 1 cycle + bonus de cache par clic, plafond de 20 clics/s pris en compte.

## Critères d'acceptation
- Gain par clic conforme ; clics au-delà de 20/s ignorés.
- Compteur de clics conservé dans les statistiques (pour les succès).

Réf. : GDD §6. Domaine ECO.
## Conception retenue (2026-11-29)

Spec : `_docs/specs/feat-GIRA-5-ticket.md` — branche `feat/GIRA-5-clic-calculer`.

- `click(state, window, nowMs)` pur dans `src/engine/click.ts` : gain `1 + bonus de cache` (bonus = point d'extension, 0 jusqu'à GIRA-6), crédité à `cycles` et `cyclesEarned`.
- Plafond 20 clics/s par **fenêtre glissante d'1 s** sur des instants injectés (horloge monotone de la plateforme) ; la fenêtre est transitoire, hors `GameState`. Écartés : jeton par tick, fenêtre dans l'état, seau à jetons.
- `GameState.clickCount` : clics pris en compte, conservé au prestige (statistique).
- Équilibrage : premier Cœur ≈ 43 s à 3 clics/s (≈ 143 s sans clic) → objectif < 1 min atteint, aucune valeur modifiée.
- Règles : `[BR-ECO-CLICK-GAIN]`, `[BR-ECO-CLICK-RATE-CAP]`, `[BR-ECO-CLICK-COUNT]`.

## Résumé de livraison

Spec archivée : `_docs/specs/archives/feat-GIRA-5-ticket.md` — merge local de `feat/GIRA-5-clic-calculer` dans `main` (pas de remote, pas de MR ; revue différée, mode autonome).

**Exigences réalisées**
- [x] Bouton « Calculer » : 1 cycle + bonus de cache (point d'extension `clickBonus`, 0 jusqu'à GIRA-6), crédité aux cycles et aux cycles gagnés.
- [x] Plafond de 20 clics/s par fenêtre glissante d'1 s sur instants injectés (`monotonicNow` de la plateforme) ; clics au-delà ignorés (état inchangé).
- [x] `GameState.clickCount` (clics pris en compte), conservé au prestige.
- [x] Équilibrage vérifié par calcul : premier Cœur ≈ 43 s à 3 clics/s → objectif < 1 min atteint, aucune valeur modifiée.
- [x] Chrome headless : 5 clics → +5 ; rafale de 100 clics → +20. `make check` vert.

**Règles métier**

| Règle | Statut | Note |
|-------|--------|------|
| `[BR-ECO-CLICK-GAIN]` | créée | bonus de cache nul jusqu'à GIRA-6 |
| `[BR-ECO-CLICK-RATE-CAP]` | créée | fenêtre glissante, fenêtre hors `GameState` (décision autonome) |
| `[BR-ECO-CLICK-COUNT]` | créée | conservé au prestige (décision autonome) |