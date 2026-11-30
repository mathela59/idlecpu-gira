---
id: GIRA-21
type: story
title: Améliorations, prestige « Nouveau modèle » et succès refondus
status: done
parent: GIRA-16
assignee: matthieu.helary
priority: medium
points: 5.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-30T08:54:38+00:00'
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

Spec : `_docs/specs/archives/feat-GIRA-21-ticket.md` · branche : `feat/GIRA-21-upgrades-prestige-achievements`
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
  tick), 7 cachés : 99 °C, énergie uniquement renouvelable (solaire,
  éolien, hydraulique ≥ 1 MW, aucune autre source achetée), requête servie à la main
  pendant un pic majeur (amplitude ≥ ×4,5, compteur d'état `majorPeakClicks`), plus les
  quatre cachés historiques. Coût par tick mesuré par un test (`scripts/`).
- **Sauvegarde v10** : `majorPeakClicks` ; migrations v7 → v8 → v9 réservées à GIRA-19 et
  GIRA-20 pendant le développement, remplacées par les leurs aux deux intégrations.
- Écartés : cycle d'import `upgrades.ts` ↔ `throughput.ts` ; déblocage du succès de pic
  dans `click()` (deux chemins d'obtention) ; retrait des succès cachés historiques
  (perte à la migration).

## Résumé de livraison

Branche `feat/GIRA-21-upgrades-prestige-achievements`, à jour de `main` (GIRA-19 et GIRA-20
fusionnés), prête à être fusionnée. `make check` vert (925 tests), `make ui-audit` et
`make pwa-audit` PASS, `sdd-rule-id-check.sh --audit` vert (163 identifiants). Revue
différée (mode autonome).

### Exigences réalisées

- **Améliorations** : 39 améliorations en six familles (Overclocking par GPU, Décodage
  spéculatif, Quantification, Undervolting, Équilibreur de charge, Cache de prompts), coûts
  et conditions du GDD §6, états possédée / disponible / verrouillée, remises à zéro par un
  nouveau modèle. Effets dans le tick, un test par famille : calcul ×3 et puissance ×1,5
  (Overclocking), calcul ×2 (Décodage), mémoire par requête ÷1,5 donc plafond mémoire ×1,5
  (Quantification), puissance max des GPU ×0,85 (Undervolting, cumulé avec l'Overclocking
  et l'overclock d'urgence), file ×3 et expiration ×1,5 (Équilibreur), bonus de clic pris
  dans la file (Cache de prompts).
- **Prestige « Nouveau modèle »** : gain et bonus inchangés (unité 1e9, +2 % par brevet) ;
  chaque champ de l'état classé abandonné / mis à jour / conservé, test exhaustif qui
  échoue pour un champ non classé (il a réclamé `temperature` puis `actions` aux deux
  intégrations) ; kit de départ redonné par construction ; « Modèle vN » / « Model vN »
  partout, plus aucun « Gen N » ni « nouvelle génération » à l'écran.
- **Succès** : 53 succès en 21 séries (GPU, tokens, requêtes, pics vécus, pics absorbés,
  clics, nouveaux modèles) dont 7 cachés — 99 °C, énergie uniquement renouvelable (≥ 1 MW
  de solaire / éolien / hydraulique, aucune autre source achetée), requête servie à la
  main pendant un pic majeur (amplitude ≥ ×4,5), et les quatre cachés historiques.
  +1 % de revenus chacun. Coût mesuré : ≈ 0,6 µs par tick en milieu de partie (≈ 7 % d'un
  tick), ≈ 1,1 µs dans le pire cas ; borne vérifiée 20 µs.
- **Sauvegarde v10** : champ `majorPeakClicks`, migration v9 → v10 sans perte, chaîne
  v6 → v7 → v8 → v9 → v10 testée depuis chaque version.
- **UI** : panneaux Améliorations, Nouveau modèle et Succès, FR / EN, aucun texte ni
  valeur visuelle en dur ; contrôles ajoutés à `ui-audit` (version du modèle, six familles,
  53 succès dont les cachés masqués).

### Règles métier

| Règle | Nature | Lien |
|-------|--------|------|
| `[BR-ECO-UPGRADE-FAMILIES]` | créée | remplace `[BR-ECO-UPGRADE-CATALOG]` |
| `[BR-ECO-QUANTIZATION-MEMORY]` | créée | étend `[BR-INFRA-MEMORY-CAP]` |
| `[BR-ECO-UNDERVOLT-POWER]` | créée | étend `[BR-ECO-LINE-TOTAL]` et `[BR-INFRA-POWER-BUDGET]` |
| `[BR-ECO-BALANCER-QUEUE]` | créée | étend `[BR-LOAD-QUEUE-OVERFLOW]` et `[BR-LOAD-QUEUE-EXPIRE]` |
| `[BR-PRES-MODEL-VERSION]` | créée | remplace `[BR-PRES-GENERATION-COUNT]` |
| `[BR-PRES-RESET-FIELDS]` | créée | étend `[BR-PRES-RESET-INFRA]` |
| `[BR-PRES-MODEL-CONFIRM]` | créée | remplace `[BR-PRES-UNLOCK-CREDITS]` |
| `[BR-ACH-CATALOG-INFERENCE]` | créée | remplace `[BR-ACH-CATALOG-LLM]` |
| `[BR-ACH-RENEWABLE-ONLY]` | créée | étend `[BR-ACH-CATALOG-INFERENCE]` |
| `[BR-ACH-PEAK-HANDSERVE]` | créée | étend `[BR-ACH-CATALOG-INFERENCE]` |
| `[BR-SAVE-FORMAT-PEAKCLICKS]` | créée | remplace `[BR-SAVE-FORMAT-ACTIONS]`, étend `[BR-SAVE-FORMAT-VERSION]` |

Règles retirées par remplacement : `[BR-ECO-UPGRADE-CATALOG]`, `[BR-PRES-GENERATION-COUNT]`,
`[BR-PRES-UNLOCK-CREDITS]`, `[BR-ACH-CATALOG-LLM]`, `[BR-SAVE-FORMAT-ACTIONS]`.

### Points à revoir par le développeur

- « Puissance installée » = apport de la ligne Énergie, « mémoire possédée » = apport de la
  ligne Mémoire, kit compris : Quantification INT8 disponible dès le début (500 cr).
- Seuils choisis : requêtes servies 1e3 à 1e15 ; pic majeur à ×4,5 ; 1 MW renouvelable,
  nucléaire et fusion exclus.
- Les quatre succès cachés du catalogue provisoire sont conservés (53 succès au lieu des
  49 du GDD strict).
- Les règles publiées avant ce ticket gardent « nouvelle génération » dans leur énoncé
  (une règle publiée ne se réécrit pas) ; le glossaire porte l'équivalence.
- Équilibrage (coûts, conditions, unité des brevets) : provisoire, recalage en GIRA-24.