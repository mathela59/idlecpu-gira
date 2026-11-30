---
id: GIRA-18
type: story
title: 'Charge : demande aléatoire, pics de charge et file d''attente'
status: in-progress
parent: GIRA-16
assignee: matthieu.helary
priority: high
points: 5.0
created: '2026-11-29T23:36:49+00:00'
updated: '2026-11-30T00:43:59+00:00'
labels:
- load
- engine
- refonte-llm
---

# Charge : demande aléatoire, pics de charge et file d'attente

Générateur pseudo-aléatoire à graine dans l'état (déterminisme conservé). Demande = demande de base × bruit × pic. Bruit toutes les 10 s, pics (probabilité, amplitude, durée, profil trapèze, aucun pic les 3 premières minutes). File d'attente bornée, débordement, expiration, statistiques (requêtes servies, perdues, pics vécus, pics absorbés). Bandeau de pic de charge et affichage de la file.

## Critères d'acceptation
- Même graine + mêmes ticks = même demande (test).
- Fréquence moyenne des pics, amplitudes et durées conformes au GDD §8.1 sur un long échantillon (test statistique).
- Débordement et expiration conformes au GDD §8.2.

Réf. : GDD v1.0 §4, §8.1, §8.2, §10. Domaine LOAD.