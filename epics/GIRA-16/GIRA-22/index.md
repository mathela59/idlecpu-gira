---
id: GIRA-22
type: story
title: Progression hors-ligne en régime établi
status: in-progress
parent: GIRA-16
assignee: matthieu.helary
priority: medium
points: 3.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-30T08:35:06+00:00'
labels:
- engine
- refonte-llm
---

# Progression hors-ligne en régime établi

Gain hors-ligne = débit en régime établi (demande de base sans bruit ni pic, température à l'équilibre, actions inactives, file inchangée) × durée, plafond 12 h ; recharges des actions qui avancent ; rapport de retour avec tokens, requêtes servies et crédits.

## Critères d'acceptation
- Régime établi calculé de façon cohérente avec le tick (test : un long `advance` sans hasard converge vers le même débit).
- Plafond, durées négatives et seuil de 60 s du rapport conservés.

Réf. : GDD v1.0 §12. Domaine ENGINE.

## Conception retenue (2026-11-30)

Spec : `_docs/specs/feat-GIRA-22-ticket.md` · Branche : `feat/GIRA-22-offline-steady`.

- **Gain** inchangé dans sa formule (débit en régime établi × durée plafonnée à 12 h,
  posé par GIRA-19) ; la règle provisoire `[BR-ENGINE-OFFLINE-STEADY]` est remplacée par
  `[BR-ENGINE-ABSENCE-GAIN]`.
- **Cohérence avec le tick** prouvée par test : 12 000 ticks sans hasard convergent vers
  le débit en régime établi (1e-6 en relatif), pour chaque goulot, depuis le froid et le
  chaud. Une option de test « charge calme » (`EngineOptions.calm`) neutralise les
  tirages ; le jeu ne la passe jamais.
- **État au retour** : la température se rapproche de la température de régime établi
  selon la durée (inertie de 60 s, `[BR-ENGINE-ABSENCE-TEMPERATURE]`) ; un pic en cours
  s'écoule pendant l'absence et n'est jamais compté absorbé
  (`[BR-ENGINE-ABSENCE-PEAK]`) ; file, bruit, générateur, chronomètre de génération
  inchangés ; rien en « perdu ».
- **Actions ponctuelles** : la mécanique de GIRA-20 (minuteries avancées, gain actions
  inactives) est branchée à l'intégration.
- **Rapport de retour** : + requêtes servies et « Limité par : <goulot du régime
  établi> » (`[BR-ENGINE-RETURN-BOTTLENECK]`).
- **Aucun champ nouveau** : la sauvegarde v11 n'est pas consommée.
- Écartés : poser la température à l'équilibre sans tenir compte de la durée ; geler le
  pic ; un champ dédié « pic traversé par une absence ».
