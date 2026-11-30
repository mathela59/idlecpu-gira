---
id: GIRA-21
type: story
title: Améliorations, prestige « Nouveau modèle » et succès refondus
status: in-progress
parent: GIRA-16
assignee: matthieu.helary
priority: medium
points: 5.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-30T01:11:18+00:00'
labels:
- eco
- pres
- ach
- refonte-llm
---

# Améliorations, prestige « Nouveau modèle » et succès refondus

Six familles d'améliorations du GDD §6 (Overclocking par niveau de GPU, Décodage spéculatif, Quantification, Undervolting, Équilibreur de charge, Cache de prompts). Prestige « Nouveau modèle » sur les crédits gagnés, bonus +2 % de revenus, périmètre conservé/remis à zéro du GDD §11, affichage « Modèle vN ». Nouveau catalogue de succès (GDD §13) avec succès cachés, +1 % de revenus.

## Critères d'acceptation
- Effets des améliorations intégrés au calcul du tick (tests par famille).
- Prestige : périmètre conforme au GDD §11 (test champ par champ).
- Catalogue de succès évalué sans coût notable par tick (mesure).

Réf. : GDD v1.0 §6, §11, §13. Domaines ECO, PRES, ACH.

## Conception retenue (2026-11-30)

Spec : `_docs/specs/feat-GIRA-21-ticket.md` · branche : `feat/GIRA-21-upgrades-prestige-achievements`
(dépend de GIRA-19 et GIRA-20, fusionnés avant ; sauvegarde v10).

- **Améliorations** : table unique de 39 améliorations en six familles (Overclocking par
  GPU, Décodage spéculatif, Quantification, Undervolting, Équilibreur de charge, Cache de
  prompts). Effets = multiplicateurs purs branchés à un seul endroit chacun : `unitDraw`
  (Undervolting, puissance de l'Overclocking), `queueCapacity` / `queueTimeoutSeconds`
  (Équilibreur), `memoryPerRequest` de GIRA-19 (Quantification, à l'intégration).
  « Mémoire possédée » et « puissance installée » = apports des lignes Mémoire et
  Énergie, kit compris (valeurs affichées sur l'écran Infrastructure).
- **Nouveau modèle** : `prestige()` construit sur la partie neuve à partir d'une liste
  explicite des champs abandonnés ; test qui parcourt toutes les clés de l'état (un champ
  non classé échoue). Affichage « Modèle vN » / « Model vN » ; le champ d'état reste
  `generation`.
- **Succès** : 53 succès en 21 séries (au plus une condition évaluée par série et par
  tick), 7 cachés : 99 °C (à l'intégration), énergie uniquement renouvelable (solaire,
  éolien, hydraulique ≥ 1 MW, aucune autre source achetée), requête servie à la main
  pendant un pic majeur (amplitude ≥ ×4,5, compteur d'état `majorPeakClicks`), plus les
  quatre cachés historiques. Coût par tick mesuré par un test (`scripts/`).
- **Sauvegarde v10** : `majorPeakClicks` ; migrations v7 → v8 → v9 réservées à GIRA-19 et
  GIRA-20 jusqu'à l'intégration.
- Écartés : cycle d'import `upgrades.ts` ↔ `throughput.ts` ; déblocage du succès de pic
  dans `click()` (deux chemins d'obtention) ; retrait des succès cachés historiques
  (perte à la migration).
