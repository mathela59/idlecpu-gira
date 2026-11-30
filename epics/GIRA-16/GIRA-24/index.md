---
id: GIRA-24
type: story
title: Simulateur d'équilibrage adapté et recalage
status: in-progress
parent: GIRA-16
assignee: matthieu.helary
priority: medium
points: 5.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-30T08:36:10+00:00'
labels:
- tooling
- eco
- refonte-llm
---

# Simulateur d'équilibrage adapté et recalage

Adapter `make simulate` au nouveau modèle : joueur de référence qui lève le goulot du moment, clics 0 / 3 / 5 par seconde, actions ponctuelles pendant les pics, prestige heuristique. Mesurer les jalons du GDD §16 et la part de requêtes perdues pendant les pics ; recaler les constantes (par remplacement de règles) jusqu'à atteindre les objectifs.

## Critères d'acceptation
- Tableau des jalons avant/après dans le GDD §16.
- Objectifs atteints à 3 clics/s, ou écart justifié.

Réf. : GDD v1.0 §16.

## Conception retenue (2026-11-30)

Spec : `_docs/specs/feat-GIRA-24-ticket.md` · branche : `feat/GIRA-24-balance-llm`.

- **Deux temps.** A (sur `main` = GIRA-19) : le simulateur. B (quand GIRA-20, 21, 22 sont
  dans `main`) : le joueur apprend les actions et les améliorations définitives, puis
  les constantes sont recalées par des règles qui remplacent.
- **Joueur de référence** `[BR-ECO-REFERENCE-PLAYER]` : chaque seconde, il lit sa ligne
  limitante (goulot du moteur en régime établi, pour une cible « marge × demande de
  base » ; ses clics comptent dans sa capacité de service), essaie chaque candidat de
  cette ligne et chaque amélioration, achète le mieux noté (crédits manquants + coût /
  apport relatif). Prestige quand il double ses brevets (ou après 12 h).
  Alternative écartée : gain de revenu marginal pur, qui se bloque sur les compléments
  (GPU sans énergie, calcul = demande).
- **Objectifs vérifiés** `[BR-ECO-BALANCE-MILESTONES]`, `[BR-LOAD-PEAK-BALANCE]` : jalons
  du GDD §16 en médiane de 5 graines à 3 clics/s ; la moitié au moins des pics ×2
  absorbés sans action, moins de la moitié des ×5. Code de sortie 1 si manqué.
- **Constat structurant** : aucun pic n'est jamais absorbé aujourd'hui, parce que la
  file expire dès qu'elle n'est pas vide. Le recalage remplacera la règle d'expiration
  (patience : seule la part de la file au-delà de ce que le débit local sert pendant le
  délai expire) et la capacité fixe de 50 requêtes (secondes de demande de base).
- Aucun champ d'état, aucune version de sauvegarde.
