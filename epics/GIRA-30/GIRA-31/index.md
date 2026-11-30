---
id: GIRA-31
type: story
title: 'Recherche : dépenser ses brevets dans un arbre de nœuds'
status: in-progress
parent: GIRA-30
assignee: matthieu.helary
created: '2026-11-30T13:19:51+00:00'
updated: '2026-11-30T13:20:22+00:00'
labels:
- pres
- eco
---

# Recherche : dépenser ses brevets dans un arbre de nœuds
À chaque nouveau modèle, le joueur dépense des **points de recherche** dans un arbre de
10 à 15 nœuds. Chaque brevet gagné donne 1 point ; les brevets gardent leur +2 % de
revenus. Exemples de nœuds : démarrer avec un GPU professionnel, recharge des actions
ponctuelles −25 %, file plus patiente, clic ×2 pendant un pic, 3ᵉ action ponctuelle.

- Le prestige devient une décision ; chaque génération varie selon la branche suivie.
- Contraintes GDD §17 : pas une deuxième couche de prestige (se greffe sur « Nouveau
  modèle ») ; **aucun nœud n'automatise les achats**.
- Impacts attendus : état sauvegardé (format v12), écran de recherche, règles PRES/ECO,
  recalage au simulateur (`make simulate`).
Spec : `_docs/specs/feat-GIRA-31-ticket.md` — branche `feat/GIRA-31-research` (locale).
Conception (2026-11-30) : 12 nœuds en 3 branches (1 / 3 / 10 / 30 points), points dérivés
(brevets − coûts), achats définitifs, vue Recherche dans l'écran Prestige, 3ᵉ action
« Rush » (clics ×5, 20 s) ; format de sauvegarde v12 ; 15 règles à créer.
