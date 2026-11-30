---
id: GIRA-23
type: story
title: 'Tableau de bord : écran principal et finitions UI'
status: done
parent: GIRA-16
assignee: matthieu.helary
priority: medium
points: 5.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-30T10:14:59+00:00'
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
- Spec : `_docs/specs/archives/feat-GIRA-23-ticket.md` — branche `feat/GIRA-23-dashboard`.

## Résumé de livraison

Spec archivée : `_docs/specs/archives/feat-GIRA-23-ticket.md` · Branche :
`feat/GIRA-23-dashboard` (à jour de `main` : GIRA-20, 21, 22 et 24 intégrés). Pas de MR
(pas de dépôt distant) : fusion locale par l'agent principal.

### Exigences réalisées

- **Tableau de bord** (GDD §15, écran 1) : premier onglet « Accueil » sur mobile (6
  onglets ≥ 44 px), colonne gauche permanente à partir de 60 rem ; en-tête sur tous les
  écrans (crédits, revenus/s, débit, pastille de goulot, bandeau de pic) ; « Traiter » et
  actions ponctuelles dans le dock.
- **Facteur limitant lisible d'un coup d'œil** (retour du développeur) : goulot en titre,
  cinq plafonds comparés en tok/s (barres, valeur toujours écrite, échelle bornée à
  4 × le plus petit), raison écrite, bouton « quoi acheter » qui ouvre la bonne ligne de
  l'écran Infrastructure ; visible sans défilement à 360 × 740, pic compris (contrôlé par
  `ui-audit`, aussi avec un avis de sauvegarde affiché).
- **Mouvement qui reflète l'état réel** (retour du développeur) : schéma de flux
  demande → file → GPU → crédits (cadences par paliers selon demande et débit, réservoir
  de la file, gouttes de débordement, halo des GPU selon l'utilisation, teinte thermique),
  quatre jauges animées (énergie, température, mémoire, demande), bandeau de pic qui
  pulse, gains flottants, achat qui s'illumine ; uniquement `transform` / `opacity`,
  figé en mouvement réduit, chaque valeur écrite.
- **Accords FR / EN** (`plural()`), plus de « +364,57 Cycle » ni de « 1 clics » ;
  quantités d'équipement en « N × nom ».
- **Finitions** des 7 écrans, unités traduites, captures 360 px et 1280 px en FR et EN
  (92 captures, relues).
- Intégration de GIRA-24 : le flux suit l'expiration au-delà de la patience ; la file
  s'écrit « en attente » puis « / capacité » (capacité en k ou M).
- `make check` vert (1 123 tests) ; `ui-audit` et `pwa-audit` PASS ; vérification
  complète PASS (constats mineurs corrigés) ; audit des identifiants vert (184).
- Non fait (décisions consignées dans la spec) : anneau de recharge des actions (barre
  de GIRA-20 gardée, conforme à `transform` / `opacity`) ; patience de la file non
  affichée (place à 360 px).

### Règles métier

| Règle | Statut | Lien |
|-------|--------|------|
| `[BR-INFRA-CAPS-COMPARED]` | créée | étend `[BR-INFRA-BOTTLENECK-SHOWN]` |
| `[BR-INFRA-BOTTLENECK-REMEDY]` | créée | étend `[BR-INFRA-BOTTLENECK-PICK]` |
| `[BR-INFRA-GAUGE-DASHBOARD]` | créée | remplace `[BR-INFRA-GAUGE-DISPLAY]` (retirée) |
| `[BR-LOAD-FLOW-DIAGRAM]` | créée | remplace `[BR-LOAD-QUEUE-DISPLAY]` (retirée) |
| `[BR-UI-DASHBOARD-SCREEN]` | créée | — |
| `[BR-UI-DASHBOARD-FOLD]` | créée | étend `[BR-UI-THUMB-REACH]` |
| `[BR-UI-LIVE-MOTION]` | créée | étend `[BR-UI-REDUCED-MOTION]` |
| `[BR-LANG-PLURAL-AGREEMENT]` | créée | étend `[BR-LANG-CATALOG-COMPLETE]` |