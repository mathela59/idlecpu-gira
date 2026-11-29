---
id: GIRA-8
type: story
title: Progression hors-ligne et rapport de retour
status: done
parent: GIRA-1
assignee: matthieu.helary
priority: high
points: 2.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T21:51:56+00:00'
labels:
- engine
- mvp
---

# Progression hors-ligne et rapport de retour

À la reprise : gain = production/s × durée d'absence, plafond 12 h, durée négative → gain nul. Modale « rapport de retour ».

## Critères d'acceptation
- Plafond de 12 h respecté ; changement d'horloge sans pénalité ni gain.
- Rapport affiché avec durée et cycles gagnés.

Réf. : GDD §8. Domaine ENGINE.
## Conception retenue (2026-11-29)

- Spec : `_docs/specs/feat-GIRA-8-ticket.md` — branche `feat/GIRA-8-progression-hors-ligne`.
- Moteur pur `src/engine/offline.ts` : `applyOffline(state, awayMs)` (gain = production/s × durée, plafond 12 h, durée ≤ 0 ou non finie → état inchangé, crédit aux cycles gagnés) et `advanceWithOffline` (crédite l'`overflowMs` de `advance` au-delà du rattrapage de 5 s).
- Reprise à l'ouverture : `wallNow() − savedAt` (horodatage GIRA-7), calculée par l'UI. Retour sur l'onglet resté ouvert : excédent de la boucle (horloge monotone) — une seule source de temps par cas, pas de double comptage.
- Rapport de retour (modale sur `Modal.svelte`) si absence ≥ 60 s : durée et cycles gagnés, mention du plafond.
- Écarté : calcul `visibilitychange` en temps mur pour l'onglet (doublon avec l'excédent de la boucle, sensible aux changements d'horloge).
## Résumé de livraison

Exigences réalisées (spec archivée `_docs/specs/archives/feat-GIRA-8-ticket.md`) :

- `applyOffline` (moteur pur) : gain = production/s au départ × durée, plafond 12 h, durée négative/nulle/non finie → état inchangé (changement d'horloge sans pénalité ni gain), gain compté dans les cycles gagnés, aucun tick compté.
- Reprise à l'ouverture (`wallNow() − savedAt`, horodatage GIRA-7) et au retour sur l'onglet resté ouvert (`advanceWithOffline` crédite l'`overflowMs` de `advance`, auparavant perdu).
- Modale « rapport de retour » (durée, cycles gagnés, mention du plafond) dès 60 s d'absence ; sauvegarde immédiate après une reprise avec gain.
- Vérifié dans Chrome headless (2 h, 30 h plafonné, 30 s sans rapport, horloge reculée, onglet resté ouvert 10 min).

| Règle | Statut |
|-------|--------|
| `[BR-ENGINE-OFFLINE-GAIN]` | créée |
| `[BR-ENGINE-OFFLINE-RESUME]` | créée, étend `[BR-ENGINE-CATCHUP-CAP]` (réciproque posée) |
| `[BR-ENGINE-RETURN-REPORT]` | créée |
| `[BR-ENGINE-DETERMINISM]`, `[BR-ECO-EARNED-TRACK]`, `[BR-ECO-PRODUCTION-FORMULA]`, `[BR-SAVE-FORMAT-VERSION]` | respectées |
