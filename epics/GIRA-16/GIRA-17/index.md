---
id: GIRA-17
type: story
title: 'Moteur : crédits, cinq lignes d''équipement, paliers et sauvegarde v6'
status: todo
parent: GIRA-16
priority: highest
points: 8.0
created: '2026-11-29T23:36:49+00:00'
updated: '2026-11-29T23:36:49+00:00'
labels:
- eco
- save
- refonte-llm
---

# Moteur : crédits, cinq lignes d'équipement, paliers et sauvegarde v6

Remplacer cycles et générateurs par les crédits et les cinq lignes d'équipement (Calcul, Mémoire, Énergie, Refroidissement, Clients), chacune de 8 niveaux, avec coûts, dévoilement, paliers ×2 et achat groupé. Kit de départ. Débit **provisoire** : `min(calcul, demande de base)` en tokens, revenu au prix de 0,01 crédit/token (les contraintes mémoire/énergie/chaleur et le hasard arrivent avec les tickets suivants). Sauvegarde v6 : les sauvegardes v1–v5 sont mises de côté, partie neuve, message. Écran Infrastructure avec sélecteur de ligne. Les mécaniques dépendantes (améliorations, prestige, succès, hors-ligne, clic) sont adaptées a minima pour rester jouables, leur refonte complète vient ensuite.

## Critères d'acceptation
- Plus aucune notion de cycle ni de générateur dans le code, l'UI et les dictionnaires.
- Coûts, dévoilement, paliers et achat groupé conformes au GDD §5, pour les 5 lignes.
- Une sauvegarde v5 se « met de côté » sans perte et une partie neuve démarre.
- Les règles du paradigme « cycles » devenues fausses sont remplacées (lien Remplace / Remplacée par), jamais réécrites.

Réf. : GDD v1.0 §3, §5, §14. Domaines ECO, SAVE.
