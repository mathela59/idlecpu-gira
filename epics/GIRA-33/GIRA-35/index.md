---
id: GIRA-35
type: story
title: 'Pics annoncés et gérés : préavis, priorité des clients, limitation de débit'
status: in-progress
parent: GIRA-33
assignee: matthieu.helary
priority: high
created: '2026-12-01T14:09:11+00:00'
updated: '2026-12-02T08:12:10+00:00'
labels:
- load
---

# Pics annoncés et gérés : préavis, priorité des clients, limitation de débit
Piste A de l'epic GIRA-33 : rendre les pics de charge **anticipables et pilotables**.

- **Préavis** : un pic est annoncé 20 à 30 s avant (amplitude estimée, peut-être
  imprécise), le temps de déclencher une action, vider la file, refroidir.
- **Décisions pendant le pic** : servir d'abord les clients premium ou gratuits (effet
  sur le prix et la réputation), limiter volontairement le débit, couper une partie de
  la charge pour protéger la réputation.
- Pics **typés** (écartés par GIRA-30, repris ici) : par ex. pic de requêtes longues
  (mémoire), pic soutenu mais faible, rafale brève.
- Contraintes : tirage à graine déterministe (§4), hors-ligne sans pic (§12), le joueur
  absent n'est pas pénalisé (§1). Recalage au simulateur (`[BR-LOAD-PEAK-BALANCE]`).