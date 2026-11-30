---
id: GIRA-18
type: story
title: 'Charge : demande aléatoire, pics de charge et file d''attente'
status: in-progress
parent: GIRA-16
assignee: matthieu.helary
priority: high
points: 5.0
created: '2026-11-29T23:36:49+00:00'
updated: '2026-11-30T00:43:59+00:00'
labels:
- load
- engine
- refonte-llm
---

# Charge : demande aléatoire, pics de charge et file d'attente

Générateur pseudo-aléatoire à graine dans l'état (déterminisme conservé). Demande = demande de base × bruit × pic. Bruit toutes les 10 s, pics (probabilité, amplitude, durée, profil trapèze, aucun pic les 3 premières minutes). File d'attente bornée, débordement, expiration, statistiques (requêtes servies, perdues, pics vécus, pics absorbés). Bandeau de pic de charge et affichage de la file.

## Critères d'acceptation
- Même graine + mêmes ticks = même demande (test).
- Fréquence moyenne des pics, amplitudes et durées conformes au GDD §8.1 sur un long échantillon (test statistique).
- Débordement et expiration conformes au GDD §8.2.

Réf. : GDD v1.0 §4, §8.1, §8.2, §10. Domaine LOAD.
## Conception retenue (2026-11-30)

Spec : `_docs/specs/feat-GIRA-18-ticket.md` · Branche : `feat/GIRA-18-load-queue`.

- **Hasard** : générateur mulberry32 pur (`src/engine/random.ts`), état entier 32 bits dans `GameState.rng` (sauvegardé, conservé au prestige) ; graine fournie par la plateforme (`randomSeed()`, `crypto.getRandomValues`) à la création d'une partie. Écarté : xoshiro128** (4 mots d'état sans gain utile).
- **Demande** = base × bruit × pic ; un **chronomètre de génération** (`generationTicks`) cadence le bruit (cible tous les 100 ticks), le tirage des pics (tous les 10 ticks, 1/300, après 1 800 ticks) ; pic = `{ amplitude, durée, écoulé, perte }`, trapèze 15/70/15.
- **File** (`BigNum`, 50 req) : arrivées → service `min(calcul, file)` → **débordement après service** (écart au GDD §10 signalé et corrigé : sinon le service plafonne à 500 req/s) → expiration `file × 0,1 / 30` → hasard. File remise exactement à 0 si tout est servi (sinon aucun pic ne serait jamais absorbé).
- **Clic** servi depuis la file dès GIRA-18 (file vide : compté, sans gain) ; le reste du clic et les actions restent en GIRA-20.
- **Hors-ligne** sans hasard : `min(calcul, demande de base × 200)`, file/bruit/pic gelés (GIRA-22 fera le régime établi).
- **Statistiques** requêtes servies / perdues, pics vécus / absorbés, conservées au prestige. **Sauvegarde v7** + migration v6 → v7.
- **UI** : bandeau de pic (`LoadBanner`, région polie début/fin), file et demande courante dans l'en-tête, statistiques dans l'onglet Succès.
- Règles créées : 12 `[BR-LOAD-…]`, `[BR-ENGINE-SEEDED-RANDOM]`, `[BR-ENGINE-OFFLINE-BASE-RATE]`, `[BR-ECO-CLICK-QUEUE]`, `[BR-PRES-RESET-LOAD]`, `[BR-SAVE-FORMAT-LOAD]`, `[BR-SAVE-VALIDATE-LOAD]`, `[BR-SAVE-MIGRATE-LOAD]`.
