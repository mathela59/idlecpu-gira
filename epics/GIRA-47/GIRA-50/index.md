---
id: GIRA-50
type: story
title: 'Design v2 — formatage des nombres : espace insécable avant l''unité, chiffres
  tabulaires partout, compteur qui roule à chaque image'
status: in-progress
parent: GIRA-47
assignee: matthieu.helary
points: 2.0
created: '2026-12-04T16:14:51+00:00'
updated: '2026-12-04T17:48:47+00:00'
labels:
- ui
- lang
---

# Design v2 — formatage des nombres : espace insécable avant l'unité, chiffres tabulaires partout, compteur qui roule à chaque image
Le formatage est déjà centralisé (`src/engine/format.ts` + `src/ui/i18n/format.ts`,
[BR-ENGINE-FORMAT-PREFIX], [BR-LANG-FORMAT-LOCALE], [BR-LANG-UNIT-LOCALE]) et produit
déjà `4,64 Tcr`. Reste :

- espace **insécable** (U+202F ou U+00A0) entre nombre et unité → nouvelle règle qui
  étend [BR-LANG-UNIT-LOCALE] ;
- chiffres tabulaires sur toute valeur (classe/utilitaire unique au lieu de 20 déclarations) ;
- unités manquantes du design (°C, kW/GW déjà via SI) ;
- compteur de crédits interpolé à chaque image **sans jamais dépasser** la valeur réelle
  (troncature de [BR-ENGINE-FORMAT-PREFIX]).
- Hors périmètre : économie, ticks.
