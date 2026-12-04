---
id: GIRA-52
type: story
title: 'Design v2 — scène FlowPipeline desktop (1344 × 480) : traînées colorées par
  ressource, baies GPU, conduits Mémoire/Énergie/Froid, goulot en danger'
status: in-progress
parent: GIRA-47
assignee: matthieu.helary
priority: high
points: 8.0
created: '2026-12-04T16:14:51+00:00'
updated: '2026-12-04T17:46:15+00:00'
labels:
- ui
- infra
---

# Design v2 — scène FlowPipeline desktop (1344 × 480) : traînées colorées par ressource, baies GPU, conduits Mémoire/Énergie/Froid, goulot en danger
Remplacer le rendu de `FlowDiagram` / `FlowCanvas` par la scène de
`docs/design/maquettes/Main.dc.html` (repère 1344 × 480), en conservant le moteur
canvas existant (une seule boucle rAF, pool de particules, pause page cachée,
`particles.ts`, `cluster-layout.ts`) — pas de `offset-path` CSS.

- Particules en traînées colorées par ressource ; conduits pointillés qui défilent.
- Grappes GPU en baies de 32 cellules, cellules allumées ∝ charge, ventilateur ∝ charge.
- Conduits Mémoire / Énergie / Froid montant vers les grappes ; arc doré vers le solde.
- Densité = f(débit) log, ≤ ~60 particules ; vitesse = f(contrainte) ; goulot en
  `danger`, ralenti ×0,4, accumulation ; interpolation ~300 ms.
- `role="img"` + `aria-label` ; ligne d'état texte = source de vérité ; mouvement réduit
  = aucune particule.

**Règles à remplacer (acté le 2026-12-04)** :
[BR-UI-PARTICLE-FLOW] (vitesse constante, paliers, 160 points, points ronds),
[BR-UI-GPU-CLUSTERS] (un nœud par GPU plafonné 12/6), [BR-UI-INFRA-SATELLITES]
(liaisons en équerre), [BR-LOAD-FLOW-DIAGRAM].
- Données lues depuis les vues existantes (`flowView`, `clusterView`, `infra.ts`) ;
  aucune modification du moteur.
