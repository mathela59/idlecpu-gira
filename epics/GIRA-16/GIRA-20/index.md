---
id: GIRA-20
type: story
title: Clic « Traiter » et actions ponctuelles
status: done
parent: GIRA-16
assignee: matthieu.helary
priority: medium
points: 3.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-30T08:46:59+00:00'
labels:
- eco
- load
- refonte-llm
---

# Clic « Traiter » et actions ponctuelles

Le clic sert une requête de la file (+ bonus cache de prompts), rien si la file est vide, plafond de 20 clics/s conservé. Actions ponctuelles Overclock d'urgence et Cloud burst : effets, durées, recharges, déblocage, recharge en temps de jeu, remise à zéro au prestige. Boutons avec recharge visible.

## Critères d'acceptation
- Clic conforme au GDD §7, actions conformes au GDD §8.3 (tests).
- Les actions modifient bien la chaleur et l'énergie (overclock) ou n'y touchent pas (cloud burst, payé à 50 %).

Réf. : GDD v1.0 §7, §8.3. Domaines ECO, LOAD.

## Conception retenue (2026-11-30)

Spec : `_docs/specs/archives/feat-GIRA-20-ticket.md` · Branche : `feat/GIRA-20-click-actions` (fusion après GIRA-19, sauvegarde v9).

- **Clic** : la formule de GIRA-18 (`[BR-ECO-CLICK-QUEUE]`) est conforme au GDD §7 et conservée. Ajouts : message discret « File vide » au clic sur file vide ; clic **hors infrastructure** (aucun plafond, ni mémoire, ni énergie, ni chaleur, toujours payé au prix normal). **Décision** : un clic sur file vide **reste compté** (statistique de clics, plafond de 20 clics/s) — sinon les succès de clics et le Cache de prompts deviendraient inatteignables dès que l'infrastructure suffit à la demande, et le joueur aurait intérêt à sous-investir.
- **Actions ponctuelles** : minuteries `activeTicks` / `cooldownTicks` par action dans `GameState.actions` (temps de jeu) ; état (verrouillée, prête, en cours, en recharge) et déblocage dérivés (pics vécus ≥ 1 / 3, conservés au prestige). La **recharge commence à la fin de l'effet**. Déclenchement = fonction pure `triggerAction` (même référence d'état si refusé).
- **Overclock d'urgence** : calcul ×2 et puissance max des GPU ×2, appliqués au niveau de la ligne Calcul (`computeCapacity`, `gpuMaxDraw`). **Cloud burst** : capacité louée = apport de la ligne Calcul hors overclock d'urgence et bridage ; **local d'abord, loué pour le reste**, part louée payée à 50 %.
- **Hors-ligne** : minuteries avancées de l'absence, gain calculé actions inactives. **Prestige** : minuteries à zéro.
- **Sauvegarde v9** : migration v8 → v9 (`actions` à zéro) ; réservation v7 → v8 jusqu'à la fusion de GIRA-19.
- **UI** : `ActionBar` / `ActionButton` dans la zone d'action (au-dessus de « Traiter » sur mobile), état en toutes lettres, barre de progression, `aria-disabled` (bouton toujours focalisable), région polie pour les transitions.
- **Écarté** : état stocké (redondant) ; facteur d'overclock par exemplaire (affichage qui clignote) ; partage local / loué au prorata (pénaliserait le joueur) ; ne plus compter les clics sur file vide.
- **Intégration GIRA-19** : `gpuMaxDraw` dans `infraCapacities`, part louée ajoutée après le débit local (hors mémoire / énergie / chaleur), `[BR-SAVE-FORMAT-ACTIONS]` remplace la règle du format v8 de GIRA-19.

## Résumé de livraison

Spec archivée : `_docs/specs/archives/feat-GIRA-20-ticket.md` · Branche : `feat/GIRA-20-click-actions`, à jour de `main` (GIRA-19 fusionné dedans), prête à être fusionnée par l'agent principal.

### Exigences réalisées
- **Clic (GDD §7)** : formule de GIRA-18 vérifiée conforme et conservée (une requête de la file + bonus du cache pris dans la file, file partielle servie, plafond de 20 clics/s, compteur conservé au prestige). Ajouts : message discret flottant « File vide » + annonce polie unique au clic sur file vide ; clic **hors infrastructure** figé par règle et tests (aucun plafond calcul / mémoire / énergie / bridage, température, puissance et mémoire utilisée inchangées, prix normal même pendant un cloud burst). **Décision : un clic sur file vide reste compté** (GDD §7 précisé).
- **Actions ponctuelles (GDD §8.3)** : module `src/engine/actions.ts` — minuteries `activeTicks` / `cooldownTicks` en ticks de jeu dans `GameState.actions`, état et déblocage dérivés (1 / 3 pics vécus, conservés au prestige), `triggerAction` pur (même référence d'état si verrouillée, en cours ou en recharge), recharge après l'effet (300 + 3 000 ticks, 600 + 6 000 ticks).
- **Overclock d'urgence** : calcul nominal ×2 et puissance max des GPU ×2 → puissance demandée et chaleur ×2 à utilisation égale, facteur d'énergie calculé sur le besoin doublé (sans marge d'énergie, gain réduit au prorata : rien ne casse).
- **Cloud burst** : capacité louée = apport de la ligne Calcul (hors overclock d'urgence et bridage), ajoutée après le débit local ; local d'abord, loué pour le reste ; hors mémoire, énergie, chaleur, utilisation ; part louée payée à 50 % (tick et revenu par seconde affiché) ; goulot « Demande » quand local + loué servent tout.
- **Hors-ligne** : minuteries avancées de l'absence, régime établi et gain calculés actions inactives. **Prestige** : minuteries remises à zéro, déblocage conservé.
- **Sauvegarde v9** : `actions` validé strictement (bornes, exclusivité durée / recharge, nul si verrouillée), migration v8 → v9, chaîne v6 → v7 → v8 → v9 testée.
- **UI** : `ActionBar` / `ActionButton` dans la zone d'action (au-dessus de « Traiter » sur mobile, dessous sur grand écran) — quatre états écrits en toutes lettres, barre de progression, `aria-disabled` (bouton toujours focalisable), annonces polies aux changements d'état, FR/EN, tokens (`--size-action`), icônes `flame` / `cloud`, mouvement réduit respecté ; revenu de l'en-tête à 50 % pour la part louée. `make ui-audit` et `make pwa-audit` PASS.
- **Docs** : GDD §7, §8.3, §10, §14 précisés ; glossaire, modèle de données v9, design system, règles techniques et front LOAD / ECO / ENGINE / INFRA / SAVE / PRES.

### Règles métier
| Règle | Statut | Lien |
|-------|--------|------|
| `[BR-ECO-CLICK-EMPTY-NOTICE]`, `[BR-ECO-CLICK-BYPASS-INFRA]` | créées | étendent `[BR-ECO-CLICK-QUEUE]` |
| `[BR-LOAD-ACTION-UNLOCK]` | créée | étend `[BR-LOAD-STATS-GLOBAL]` |
| `[BR-LOAD-ACTION-TRIGGER]`, `[BR-LOAD-ACTION-BUTTONS]` | créées | — |
| `[BR-LOAD-ACTION-TIMERS]` | créée | étend `[BR-LOAD-TICK-ORDER]` |
| `[BR-LOAD-OVERCLOCK-BOOST]` | créée | étend `[BR-INFRA-THROUGHPUT-CAPS]` et `[BR-INFRA-GPU-POWER-DRAW]` |
| `[BR-LOAD-BURST-CAPACITY]` | créée | étend `[BR-LOAD-QUEUE-SERVE-LOCAL]` et `[BR-INFRA-BOTTLENECK-PICK]` |
| `[BR-LOAD-BURST-HALF-PRICE]` | créée | étend `[BR-ECO-TOKEN-PRICE]` |
| `[BR-LOAD-ACTION-OFFLINE]` | créée | étend `[BR-ENGINE-OFFLINE-STEADY]` |
| `[BR-PRES-RESET-ACTIONS]` | créée | étend `[BR-PRES-RESET-INFRA]` |
| `[BR-SAVE-FORMAT-ACTIONS]` | créée | étend `[BR-SAVE-FORMAT-VERSION]`, remplace `[BR-SAVE-FORMAT-THERMAL]` (retirée) |

Vérification : `make check` vert sur la branche à jour de `main` (825 tests), `sdd-verify` PASS, audit des identifiants vert (152 définitions, 15 liens déclarés consignés avec réciproques). Revue : aucune (revue différée, mode autonome). Pas de remote : aucun push. Fusion dans `main` laissée à l'agent principal.