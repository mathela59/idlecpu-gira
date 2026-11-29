---
id: GIRA-4
type: story
title: 'Économie : générateurs, coûts, paliers et achat groupé'
status: done
parent: GIRA-1
assignee: matthieu.helary
priority: high
points: 5.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T21:27:09+00:00'
labels:
- eco
- mvp
---

# Économie : générateurs, coûts, paliers et achat groupé

Les 8 générateurs (Thread → Cluster quantique), coût exponentiel, dévoilement à 50 % du coût de base, paliers ×2 (10, 25, 50, 100, 200, 300, 400, 500 puis tous les 100), achat ×1 / ×10 / ×100 / Max, formule de production.

## Critères d'acceptation
- Coût = coûtBase × croissance^possédés ; coût cumulé correct pour les achats groupés.
- Paliers appliqués et prochain palier exposé à l'UI.
- Production totale conforme à la formule du GDD §10.

Réf. : GDD §5.1, §5.2, §10. Domaine ECO.
## Conception retenue (2026-11-29)

- Spec : `_docs/specs/feat-GIRA-4-ticket.md` — branche `feat/GIRA-4-generateurs-achat`.
- Moteur : `generators.ts` (table des 8 générateurs, coût exponentiel, coût cumulé en série géométrique, quantité Max, paliers 10/25/50 puis tous les 100, dévoilement), `purchase.ts` (devis + achat ; achat impossible = état inchangé), `production.ts` (formule GDD §10 avec `generatorMultiplier` / `globalMultiplier` à 1, points d'extension GIRA-6/9/10).
- État : `generators` (possédés par id) et `cyclesEarned` (cycles gagnés dans la génération, crédités au tick, non diminués par les achats).
- Partie neuve : 15 cycles de départ (un Thread), comptés dans les cycles gagnés.
- Écartés : arrondi des coûts (casse la série géométrique), stockage du dévoilement (dérivable), achat partiel en ×10/×100 (rôle de Max).
- UI minimale (`App.svelte`, `GeneratorRow.svelte`), textes en dur jusqu'à GIRA-11 ; démo GIRA-3 supprimée.
- Règles créées : `[BR-ECO-GENERATOR-TABLE]`, `-GENERATOR-REVEAL`, `-EARNED-TRACK`, `-START-CYCLES`, `-COST-GROWTH`, `-BULK-COST`, `-BUY-MAX`, `-PURCHASE-ATOMIC`, `-MILESTONE-DOUBLE`, `-PRODUCTION-FORMULA`.

## Résumé de livraison

Spec archivée : `_docs/specs/archives/feat-GIRA-4-ticket.md` — merge local de `feat/GIRA-4-generateurs-achat` dans `main` (pas de remote, pas de MR ; revue différée, mode autonome).

**Exigences réalisées**
- [x] 8 générateurs (GDD §5.1), coût `coûtBase × croissance^possédés`, coût cumulé ×1/×10/×100 en série géométrique, Max = plus grand nombre abordable.
- [x] Achat impossible (trop cher, non dévoilé, Max à 0) : état inchangé, sans exception.
- [x] Paliers 10/25/50 puis tous les 100, ×2 cumulatif ; prochain palier affiché.
- [x] Production GDD §10, multiplicateurs overclock/pipeline/brevets/succès à 1 (points d'extension `generatorMultiplier` / `globalMultiplier`).
- [x] Dévoilement à 50 % du coût de base ; `cyclesEarned` suivi au tick, non diminué par les achats.
- [x] Partie neuve à 15 cycles (premier Thread) ; vérifié dans Chrome headless (achat, puis 0,5 Cycles/s).
- [x] UI minimale (`App.svelte`, `GeneratorRow.svelte`, `labels.ts`) ; démo GIRA-3 supprimée. `make check` vert.

**Règles métier**

| Règle | Statut | Note |
|-------|--------|------|
| `[BR-ECO-GENERATOR-TABLE]` | créée | table GDD §5.1 |
| `[BR-ECO-GENERATOR-REVEAL]` | créée | 50 % du coût de base en cycles gagnés, ou ≥ 1 possédé |
| `[BR-ECO-EARNED-TRACK]` | créée | étend `[BR-ENGINE-TICK-CREDIT]` |
| `[BR-ECO-START-CYCLES]` | créée | 15 cycles de départ (décision autonome, GDD §5 complété) |
| `[BR-ECO-COST-GROWTH]` | créée | coûts non arrondis |
| `[BR-ECO-BULK-COST]` | créée | ×10 / ×100 en tout-ou-rien |
| `[BR-ECO-BUY-MAX]` | créée | — |
| `[BR-ECO-PURCHASE-ATOMIC]` | créée | — |
| `[BR-ECO-MILESTONE-DOUBLE]` | créée | — |
| `[BR-ECO-PRODUCTION-FORMULA]` | créée | multiplicateurs à 1 en attendant GIRA-6/9/10 |