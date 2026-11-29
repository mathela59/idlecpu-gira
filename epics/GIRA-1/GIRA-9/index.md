---
id: GIRA-9
type: story
title: Prestige « Nouvelle génération » et brevets
status: in-progress
parent: GIRA-1
assignee: matthieu.helary
priority: medium
points: 3.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T21:53:22+00:00'
labels:
- pres
- mvp
---

# Prestige « Nouvelle génération » et brevets

Calcul des brevets (floor(sqrt(cycles de la génération / 1e9)) moins ceux déjà obtenus), +2 %/brevet, périmètre conservé / remis à zéro, gain prévu affiché en direct, numéro de génération.

## Critères d'acceptation
- Bouton visible dès que le gain prévu ≥ 1 brevet.
- Après prestige : cycles, générateurs, améliorations à zéro ; brevets, succès, stats et réglages conservés.

Réf. : GDD §7. Domaine PRES.
## Conception retenue (2026-11-29)

- Spec : `_docs/specs/feat-GIRA-9-ticket.md` — branche `feat/GIRA-9-nouvelle-generation`.
- Moteur pur `src/engine/prestige.ts` : gain = `max(0, floor(sqrt(cyclesGagnés/1e9)) − brevets)` en `BigNum` (corrigé aux carrés parfaits), `prestige(state)` (même référence si gain < 1), `patentMultiplier` = 1 + 0,02 × brevets branché dans `globalMultiplier`.
- Périmètre : générateurs, améliorations remis à zéro ; cycles et cycles gagnés remis aux 15 cycles de départ ; brevets, clics, ticks, numéro de génération, cycles des générations passées conservés ; tout champ futur (succès, réglages) traverse le prestige (seuls les champs de la génération sont listés).
- Nouveaux champs `patents`, `generation`, `pastCyclesEarned` ; sauvegarde v3 + migration v2 → v3.
- UI : onglet « Nouvelle génération », « Gen N » dans l'en-tête, confirmation par `Modal.svelte`.
- Écarté : cumul « cycles gagnés au total » tenu à chaque crédit (dérivé à la place, aucun chemin de crédit modifié).
