---
id: GIRA-34
type: story
title: Rééquilibrer les contrats et retirer la recommandation d'achat
status: in-progress
parent: GIRA-33
assignee: matthieu.helary
priority: high
created: '2026-12-01T14:09:11+00:00'
updated: '2026-12-01T14:11:17+00:00'
labels:
- eco
- load
---

# Rééquilibrer les contrats et retirer la recommandation d'achat
Piste F, correctif rapide de l'epic GIRA-33.

- **Contrats (GIRA-32)** : le joueur de référence les refuse tous à marge ×1,2 ; la
  prime ne compense ni le risque ni la marge requise. Recaler la prime, la part de
  trafic en plus ou la condition (< 5 % de pertes) au simulateur pour qu'un contrat
  accepté soit un pari qui vaut le coup une partie du temps (objectif à chiffrer :
  part de contrats acceptés et réussis par le joueur de référence).
- **Recommandation d'achat** (§9.3, GIRA-23) : le tableau de bord désigne la ligne à
  renforcer, ce qui retire la décision. Options à trancher en spec : la retirer, la
  réserver à un nœud de recherche, ou ne garder que la mise en évidence du goulot.
- Valeurs publiées en `[BR-…]` : à remplacer, jamais à réécrire.
## Conception retenue (2026-12-01)

Spec : `_docs/specs/feat-GIRA-34-ticket.md` (validée) — branche `feat/GIRA-34-contracts-advisor`.

- **Contrats** : parts +25 / +50 / +75 / +100 % ; prime ×2 ; le joueur de référence
  accepte si le déficit du contrat tient dans k = 0,5 × la capacité de file (k et parts
  ajustés au simulateur). Cible : 30–60 % d'offres acceptées, 50–75 % de réussite, plus
  les 7 objectifs existants (simulateur à 9 objectifs).
- **Conseil d'achat** : nœud de recherche « Conseiller d'infrastructure » (nouvelle
  branche Pilotage, 1 point, sans prérequis ; arbre 13 nœuds / 133 points). Sans lui :
  pastille, plafonds et « la file se résorbe », sans « Renforcer » ni raccourci.
- **Sauvegarde v14** : 13 identifiants, nouvelles parts ; migration v13 → v14 qui
  abandonne un contrat en cours sans prime ni pénalité.
- **Écarté** : « file comprise » sans bridage (rate les pics ×2), prime seule, retrait
  pur du conseil, nœud en tête d'une branche existante, seuil de pertes relevé.
- Règles : 7 créées (`[BR-LOAD-CONTRACT-SHARES-LOW]`, `[BR-ECO-CONTRACT-REWARD-DOUBLE]`,
  `[BR-ECO-REFERENCE-CONTRACT-QUEUE]`, `[BR-ECO-CONTRACT-BALANCE]`,
  `[BR-PRES-RESEARCH-ADVISOR]`, `[BR-INFRA-REMEDY-RESEARCH]`, `[BR-SAVE-FORMAT-ADVISOR]`).
