---
id: GIRA-54
type: story
title: 'Design v2 — mise en page : desktop scène pleine largeur, mobile barre d''action
  fixe + navigation basse à 4 entrées + feuille Goulot'
status: in-progress
parent: GIRA-47
assignee: matthieu.helary
points: 5.0
created: '2026-12-04T16:14:51+00:00'
updated: '2026-12-04T20:01:24+00:00'
labels:
- ui
---

# Design v2 — mise en page : desktop scène pleine largeur, mobile barre d'action fixe + navigation basse à 4 entrées + feuille Goulot
Mise en page cible (`docs/design/README.md` § Ergonomie, maquettes Main, Mobile-Jeu,
Mobile-Infra, Mobile-Goulot) :

- Desktop (≥ 1024 px) : scène pleine largeur en haut, puis compétences, puis Goulot + achats
  (onglets + sous-onglets), navigation en tête de la colonne de gestion (5 entrées).
- Mobile (< 640 px) : en-tête collant compact 40 px, puce Goulot ouvrant une feuille,
  barre d'action fixe (TRAITER + compétences) au-dessus d'une navigation basse à
  **4 entrées** (Jeu, Infra, Améliorer, Plus) ; quantité d'achat collante.
- Tablette (640–1023 px) : une colonne, navigation en bas.
- Pastille `flow-revenue` sur l'onglet quand un achat est possible.

**Règles impactées (remplacement acté le 2026-12-04)** : [BR-UI-DASHBOARD-SCREEN] (colonne gauche ≥ 60 rem),
[BR-UI-DASHBOARD-FOLD], [BR-UI-THUMB-REACH] (inchangée, à respecter) ; point de rupture
unique 60 rem → 640 / 1024 px (design-system §3, test BREAKPOINTS, `ui-audit`).
