---
id: GIRA-23
type: story
title: 'Tableau de bord : écran principal et finitions UI'
status: in-progress
parent: GIRA-16
assignee: matthieu.helary
priority: medium
points: 5.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-30T08:38:02+00:00'
labels:
- ui
- lang
- refonte-llm
---

# Tableau de bord : écran principal et finitions UI

Écran principal en tableau de bord (GDD §15) : crédits et revenus/s, débit, file, jauges énergie / chaleur / mémoire / demande, indicateur de goulot, bandeau de pic, boutons Traiter et actions. Cohérence visuelle des 7 écrans avec le design system, unités traduites (Go/GB), accords singulier/pluriel corrects (ex. « +1 requête », « +364,57 crédits »). Captures 360 px et desktop en FR et EN.

## Critères d'acceptation
- `make ui-audit` vert (pouce, contrastes, clavier).
- Le joueur identifie le goulot en un coup d'œil (indicateur visible sans défilement à 360 px).

Réf. : GDD v1.0 §15. Domaines UI, LANG.
## Conception retenue (2026-11-30)

- **Tableau de bord** = premier onglet sur mobile (« Accueil », 6 onglets), colonne
  gauche permanente à partir de 60 rem ; en-tête compact sur tous les écrans (crédits,
  revenus/s, débit, pastille de goulot, bandeau de pic).
- **Goulot lisible** : cinq plafonds comparés en tok/s (Demande, Calcul, Mémoire,
  Énergie, Chaleur), calculés par le moteur (`throughputCaps`), goulot mis en évidence,
  conseil et raccourci vers la ligne à renforcer (`bottleneckRemedy`).
- **Schéma de flux animé** requêtes → file → GPU → tokens → crédits, en DOM + CSS
  (`transform` / `opacity`, cadences par paliers) ; figé et toujours lisible en mouvement
  réduit. Pas de bibliothèque, pas de canvas.
- **Accords** FR / EN par `plural()` dans les dictionnaires.
- Alternatives écartées : double rendu masqué par CSS, vitesses proportionnelles aux
  valeurs absolues, plafonds calculés dans l'interface.
- Aucune version de sauvegarde, aucun champ d'état.
- Spec : `_docs/specs/feat-GIRA-23-ticket.md` — branche `feat/GIRA-23-dashboard`.
