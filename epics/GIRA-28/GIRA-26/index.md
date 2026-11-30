---
id: GIRA-26
type: story
title: Améliorations de la demande clients
status: in-progress
parent: GIRA-28
assignee: matthieu.helary
created: '2026-11-30T11:14:22+00:00'
updated: '2026-11-30T11:44:39+00:00'
labels:
- eco
- load
---

# Améliorations de la demande clients

Ajouter des améliorations, débloquées et achetables, qui portent sur la **demande des
clients**. Aujourd'hui, aucune des six familles ([BR-ECO-UPGRADE-FAMILIES]) ne la cible :
la demande ne croît que par la ligne Clients ([BR-ECO-CLIENT-TABLE]) et le trafic
organique du kit de départ.

## À préciser en spec
- Effets visés : apport de la ligne Clients, trafic organique, tokens par requête,
  patience de la file, fréquence ou amplitude des pics… (une ou plusieurs familles).
- Conditions de déblocage (cf. [BR-ECO-UPGRADE-UNLOCK]) et coûts ; rangs I / II / III
  comme les autres familles.
- Effet sur l'équilibrage : le simulateur (GIRA-24) et les jalons
  [BR-ECO-BALANCE-MILESTONES] doivent rester verts.

## Critères d'acceptation
- La nouvelle famille apparaît dans le panneau Améliorations, se débloque et s'achète
  comme les autres ; remise à zéro par un nouveau modèle.
- Effet visible sur la demande (schéma de flux, jauge Demande).
- `make` (lint, tests, simulateur d'équilibrage) vert ; FR / EN.

Réf. : [BR-ECO-UPGRADE-FAMILIES], [BR-ECO-CLIENT-TABLE], GDD §6. Domaines ECO, LOAD, UI.
## Conception retenue (2026-11-30)

- Deux familles de 3 rangs (45 améliorations) : **Partenariats API** (demande de base ×1,5
  par rang) et **Référencement** (trafic organique ×4 par rang) — valeurs provisoires,
  recalage libre au simulateur.
- Déblocage sur l'apport brut de la ligne Clients ; la capacité de la file suit la demande
  de base augmentée.
- Règles : `[BR-ECO-CLIENT-UPGRADES]`, `[BR-ECO-API-PARTNERS]`, `[BR-ECO-ORGANIC-SEO]`,
  `[BR-LOAD-QUEUE-BOOSTED]`, `[BR-SAVE-CLIENT-UPGRADE-IDS]` (toutes « étend »).
- Écartés : requêtes plus riches, patience des clients, pics modifiés.

Spec : `_docs/specs/feat-GIRA-26-ticket.md` — branche `feat/GIRA-26-client-upgrades` (locale).
