---
id: GIRA-27
type: story
title: 'Réputation : prix du token selon les pics subis et absorbés'
status: todo
parent: GIRA-28
created: '2026-11-30T11:14:22+00:00'
updated: '2026-11-30T11:15:10+00:00'
labels:
- eco
- load
---

# Réputation : prix du token selon les pics subis et absorbés

Faire varier le prix du token selon une **réputation** du service, calculée à partir des
pics de charge subis et absorbés ([BR-LOAD-PEAK-ABSORBED], statistiques globales
[BR-LOAD-STATS-GLOBAL]) et, éventuellement, des requêtes perdues. Un service fiable se
vend plus cher ; un service qui perd des requêtes pendant les pics voit son prix baisser.

## Points de vigilance
- **Contredit une décision du GDD** (journal, « Paradigme 2026-11-30 ») : contraintes en
  goulot doux, « pas de casse ni de réputation ». La spec doit acter ce revirement.
- Nouvelle règle qui **étend ou remplace** [BR-ECO-TOKEN-PRICE-TUNED] (prix fixe 0,03).
- Recalage : simulateur et jalons [BR-ECO-BALANCE-MILESTONES], critère des pics
  [BR-LOAD-PEAK-BALANCE], progression hors-ligne (GIRA-22).
- Réputation dérivée des statistiques existantes, ou stockée (version de sauvegarde) ?
  Conservée ou non au prestige ?

## À préciser en spec
- Formule : fenêtre glissante des N derniers pics ou cumul, bornes du multiplicateur
  (ex. ×0,5 à ×1,5), vitesse de remontée.
- Affichage : réputation et prix courant visibles, avec leur variation expliquée.

## Critères d'acceptation
- Le prix du token affiché et le revenu suivent la réputation.
- `make` (lint, tests, simulateur d'équilibrage) vert ; FR / EN.

Réf. : [BR-ECO-TOKEN-PRICE-TUNED], [BR-LOAD-PEAK-ABSORBED], GDD §8, §10. Domaines ECO, LOAD, UI.