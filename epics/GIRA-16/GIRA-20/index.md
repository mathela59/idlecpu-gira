---
id: GIRA-20
type: story
title: Clic « Traiter » et actions ponctuelles
status: in-progress
parent: GIRA-16
assignee: matthieu.helary
priority: medium
points: 3.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-30T01:10:40+00:00'
labels:
- eco
- load
- refonte-llm
---

# Clic « Traiter » et actions ponctuelles

Le clic sert une requête de la file (+ bonus cache de prompts), rien si la file est vide, plafond de 20 clics/s conservé. Actions ponctuelles Overclock d'urgence et Cloud burst : effets, durées, recharges, déblocage, recharge en temps de jeu, remise à zéro au prestige. Boutons avec recharge visible.

## Critères d'acceptation
- Clic conforme au GDD §7, actions conformes au GDD §8.3 (tests).
- Les actions modifient bien la chaleur et l'énergie (overclock) ou n'y touchent pas (cloud burst, payé à 50 %).

Réf. : GDD v1.0 §7, §8.3. Domaines ECO, LOAD.

## Conception retenue (2026-11-30)

Spec : `_docs/specs/feat-GIRA-20-ticket.md` · Branche : `feat/GIRA-20-click-actions` (fusion après GIRA-19, sauvegarde v9).

- **Clic** : la formule de GIRA-18 (`[BR-ECO-CLICK-QUEUE]`) est conforme au GDD §7 et conservée. Ajouts : message discret « File vide » au clic sur file vide ; clic **hors infrastructure** (aucun plafond, ni mémoire, ni énergie, ni chaleur, toujours payé au prix normal). **Décision** : un clic sur file vide **reste compté** (statistique de clics, plafond de 20 clics/s) — sinon les succès de clics et le Cache de prompts deviendraient inatteignables dès que l'infrastructure suffit à la demande, et le joueur aurait intérêt à sous-investir.
- **Actions ponctuelles** : minuteries `activeTicks` / `cooldownTicks` par action dans `GameState.actions` (temps de jeu) ; état (verrouillée, prête, en cours, en recharge) et déblocage dérivés (pics vécus ≥ 1 / 3, conservés au prestige). La **recharge commence à la fin de l'effet**. Déclenchement = fonction pure `triggerAction` (même référence d'état si refusé).
- **Overclock d'urgence** : calcul ×2 et puissance max des GPU ×2, appliqués au niveau de la ligne Calcul (`computeCapacity`, `gpuMaxDraw`). **Cloud burst** : capacité louée = apport de la ligne Calcul hors overclock d'urgence et bridage ; **local d'abord, loué pour le reste**, part louée payée à 50 %.
- **Hors-ligne** : minuteries avancées de l'absence, gain calculé actions inactives. **Prestige** : minuteries à zéro.
- **Sauvegarde v9** : migration v8 → v9 (`actions` à zéro) ; réservation v7 → v8 jusqu'à la fusion de GIRA-19.
- **UI** : `ActionBar` / `ActionButton` dans la zone d'action (au-dessus de « Traiter » sur mobile), état en toutes lettres, barre de progression, `aria-disabled` (bouton toujours focalisable), région polie pour les transitions.
- **Écarté** : état stocké (redondant) ; facteur d'overclock par exemplaire (affichage qui clignote) ; partage local / loué au prorata (pénaliserait le joueur) ; ne plus compter les clics sur file vide.
- **Intégration GIRA-19** : `gpuMaxDraw` dans `infraCapacities`, part louée ajoutée après le débit local (hors mémoire / énergie / chaleur), `[BR-SAVE-FORMAT-ACTIONS]` remplace la règle du format v8 de GIRA-19.

