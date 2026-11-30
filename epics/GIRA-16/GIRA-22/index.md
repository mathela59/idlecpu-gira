---
id: GIRA-22
type: story
title: Progression hors-ligne en régime établi
status: done
parent: GIRA-16
assignee: matthieu.helary
priority: medium
points: 3.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-30T08:58:11+00:00'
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

## Résumé de livraison

Spec archivée : `_docs/specs/archives/feat-GIRA-22-ticket.md` · Branche :
`feat/GIRA-22-offline-steady` (à jour de `main` : GIRA-20 et GIRA-21 intégrés). Pas de
MR (pas de dépôt distant) : fusion locale par l'agent principal.

### Exigences réalisées

- **Régime établi cohérent avec le tick** : pour chacun des cinq goulots, depuis 25 °C
  et depuis 120 °C, 12 000 ticks sans hasard convergent vers le débit en régime établi
  (tolérance documentée 1e-6 en relatif) ; l'état au retour d'une longue absence est
  stationnaire. Option de test « charge calme » (`EngineOptions.calm`), jamais passée
  par le jeu. Aucun écart trouvé dans le régime établi de GIRA-19.
- **Gain** : débit en régime établi × durée, plafond de 12 h, durée négative / nulle /
  non finie → rien ; requêtes servies comptées, rien en « perdu ».
- **État au retour** : température rapprochée de celle du régime établi selon la durée
  (inertie de 60 s) ; pic en cours écoulé (terminé si l'absence atteint sa durée
  restante), jamais absorbé ; minuteries des actions avancées (mécanique de GIRA-20,
  branchée) ; file, bruit, générateur, chronomètre de génération inchangés.
- **Retour sur l'app restée ouverte** : même fonction, même logique.
- **Rapport de retour** (≥ 60 s) : + requêtes servies et « Limité par : <goulot du régime
  établi> », FR / EN.
- **Sauvegarde** : aucun champ nouveau, **v11 non consommée** (le format reste v10).
- `make check` vert (960 tests), `make ui-audit` et `make pwa-audit` PASS, audit des
  identifiants vert (167).

### Règles métier

| Règle | Statut | Lien |
|-------|--------|------|
| `[BR-ENGINE-ABSENCE-GAIN]` | créée | remplace `[BR-ENGINE-OFFLINE-STEADY]` (GIRA-19, retirée) ; étend `[BR-INFRA-STEADY-STATE]` |
| `[BR-ENGINE-ABSENCE-TEMPERATURE]` | créée | étend `[BR-INFRA-TEMPERATURE-INERTIA]` |
| `[BR-ENGINE-ABSENCE-PEAK]` | créée | étend `[BR-LOAD-PEAK-ABSORBED]` |
| `[BR-ENGINE-RETURN-BOTTLENECK]` | créée | étend `[BR-ENGINE-RETURN-CREDITS]` |
| `[BR-LOAD-ACTION-OFFLINE]` | inchangée | lien « étend » re-pointé vers `[BR-ENGINE-ABSENCE-GAIN]` |

### Points à revoir par le développeur

- Un pic traversé par une absence n'est **jamais absorbé**, même pour un onglet masqué
  une dizaine de secondes (ferme l'astuce « masquer l'onglet pendant le pic ») ; un seuil
  de tolérance est possible si c'est jugé trop strict.
- `peak.lost` signifie désormais « ne sera pas absorbé » (requête perdue, ou absence),
  sans requête perdue comptée : évite un champ et une version de sauvegarde.
- Température relaxée selon la durée (pas posée d'office à l'équilibre) ; chronomètre de
  génération et bruit gelés pendant l'absence (la période sans pic de début de
  génération n'est pas consommée).
- Le succès caché de température (99 °C) peut s'obtenir au premier tick du retour si le
  régime établi de l'infrastructure l'atteint.
- Ordre conservé au retour sur l'app ouverte : 5 s de ticks, puis l'absence.