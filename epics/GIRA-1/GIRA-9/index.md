---
id: GIRA-9
type: story
title: Prestige « Nouvelle génération » et brevets
status: done
parent: GIRA-1
assignee: matthieu.helary
priority: medium
points: 3.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T22:00:18+00:00'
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
## Résumé de livraison

Exigences réalisées (spec archivée `_docs/specs/archives/feat-GIRA-9-ticket.md`) :

- Moteur pur `prestige.ts` : gain = `max(0, floor(sqrt(cyclesGagnés/1e9)) − brevets)` (BigNum, exact aux carrés parfaits), `prestige()` (même référence si gain < 1), bonus +2 %/brevet dans `globalMultiplier`, cycles gagnés au total dérivés, numéro de génération.
- Périmètre : cycles et cycles gagnés ramenés aux 15 cycles de départ, générateurs et améliorations vidés ; brevets, clics, ticks, statistiques et tout champ hors génération conservés.
- Sauvegarde v3 (`patents`, `generation`, `pastCyclesEarned`), migration v2 → v3, validation stricte.
- UI : onglet « Nouvelle génération » (brevets, bonus, gain prévu en direct, seuil du prochain brevet), bouton dès gain ≥ 1, confirmation `Modal.svelte`, « Gen N » dans l'en-tête, sauvegarde immédiate. Vérifié dans Chrome headless.

| Règle | Statut |
|-------|--------|
| `[BR-PRES-PATENT-GAIN]` | créée |
| `[BR-PRES-PATENT-BONUS]` | créée, étend `[BR-ECO-PRODUCTION-FORMULA]` |
| `[BR-PRES-RESET-SCOPE]` | créée, étend `[BR-ECO-START-CYCLES]` |
| `[BR-PRES-GENERATION-COUNT]` | créée |
| `[BR-PRES-LIFETIME-EARNED]` | créée |
| `[BR-PRES-PRESTIGE-UNLOCK]` | créée |
| `[BR-SAVE-MIGRATE-PRESTIGE]` | créée, étend `[BR-SAVE-MIGRATE-CHAIN]` et `[BR-SAVE-FORMAT-VERSION]` |
| `[BR-ECO-EARNED-TRACK]`, `[BR-ECO-CLICK-COUNT]`, `[BR-ECO-UPGRADE-PURCHASE]`, `[BR-SAVE-IMPORT-STRICT]` | respectées |