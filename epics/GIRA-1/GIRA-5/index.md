---
id: GIRA-5
type: story
title: Clic actif « Calculer »
status: in-progress
parent: GIRA-1
assignee: matthieu.helary
priority: medium
points: 2.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T21:28:18+00:00'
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
