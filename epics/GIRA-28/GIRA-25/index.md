---
id: GIRA-25
type: story
title: Schéma de flux — particules animées pilotées par la demande
status: in-progress
parent: GIRA-28
assignee: matthieu.helary
created: '2026-11-30T11:12:32+00:00'
updated: '2026-11-30T11:17:56+00:00'
labels:
- ui
- animation
---

# Schéma de flux — particules animées pilotées par la demande

Remplacer le pointillé régulier des conduites du schéma de flux (`FlowDiagram`, GIRA-23)
par des particules animées en canvas qui suivent la ligne entre deux étapes
(demande → file → GPU → crédits). La densité des points suit le volume (demande en
entrée, débit en sortie) ; leur taille et leur couleur changent pendant un pic. Les
requêtes perdues (débordement / expiration de la file) se voient comme des points qui
décrochent et tombent en rouge, en proportion du taux de pertes (remplace les deux
gouttes actuelles du réservoir plein).

## Critères d'acceptation
- Rendu en canvas.
- Mouvement réduit : figé, toutes les valeurs restent écrites [BR-UI-REDUCED-MOTION].
- Nouvelle règle qui remplace [BR-UI-LIVE-MOTION] (contrainte transform / opacity
  incompatible avec le canvas).
- Performance correcte sur mobile 360 px ; aucun surcoût quand l'onglet est caché.

Réf. : GIRA-23 (schéma de flux), [BR-LOAD-FLOW-DIAGRAM]. Domaines UI, LOAD.
## Conception retenue (2026-11-30)

- **Un seul canvas** sur la rangée des dessins du schéma de flux (`FlowCanvas`, `aria-hidden`) ;
  trait de guidage estompé, points à vitesse fixe (traversée 1,5 s), espacement irrégulier.
- **Densité** : 0 à 20 points par conduite (5 paliers) — entrée = demande, sorties = débit.
- **Pic** (entrée seule) : points ×1,2 à ×1,8 selon l'amplitude, couleur d'alerte.
- **Pertes** : part des points qui tombent en rouge à la file = pertes / demande, arrondie
  au dixième supérieur ; remplace les deux gouttes CSS.
- **Mouvement réduit** : image fixe représentative, aucune boucle ; **page cachée** : boucle
  arrêtée. Simulation pure testée (`src/ui/particles.ts`), paramètres par paliers dans `flowView`.
- **Règle** : `[BR-UI-PARTICLE-FLOW]` remplace `[BR-UI-LIVE-MOTION]` (reprend tout son
  contenu ; seule la technique des conduites change).
- Écartés : particules DOM/CSS, un canvas par conduite, dessin greffé sur la boucle de jeu,
  vitesse proportionnelle au flux.

Spec : `_docs/specs/feat-GIRA-25-ticket.md` — branche `feat/GIRA-25-flow-particles` (locale, pas de remote).
