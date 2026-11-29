---
id: GIRA-10
type: story
title: Succès et bonus permanents
status: done
parent: GIRA-1
assignee: matthieu.helary
priority: medium
points: 3.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T22:08:28+00:00'
labels:
- ach
- mvp
---

# Succès et bonus permanents

Catalogue de succès (générateurs possédés, cycles cumulés, clics, générations), +1 % de production par succès, succès cachés, notification.

## Critères d'acceptation
- Succès évalués à chaque tick sans coût notable.
- Conservés au prestige ; bonus intégré au multiplicateur global.

Réf. : GDD §9. Domaine ACH.
## Conception retenue (2026-11-29)

- Spec : `_docs/specs/feat-GIRA-10-ticket.md` — branche `feat/GIRA-10-succes`.
- Moteur pur `src/engine/achievements.ts` : catalogue de 39 succès (générateurs 1/25/100, cycles gagnés au total 1e3→1e15, clics 100/1 000/10 000, générations 1/5/25, 4 cachés), `unlockAchievements` appelé par `tick` (ne teste que les succès non obtenus, métriques calculées une fois, même référence si rien de neuf), `achievementMultiplier` = 1 + 0,01 × succès dans `globalMultiplier`.
- Champ `achievements` (conservé au prestige), sauvegarde v4 + migration v3 → v4.
- UI : onglet Succès (grille, progression, cachés « ??? »), toast à l'obtention détecté par comparaison de référence après chaque avancée de la boucle.
- Écarté : seuil 500 exemplaires (catalogue déséquilibré), évaluation après chaque action (le tick suffit, ≤ 100 ms).
## Résumé de livraison

Exigences réalisées (spec archivée `_docs/specs/archives/feat-GIRA-10-ticket.md`) :

- Moteur pur `achievements.ts` : catalogue de 39 succès (24 générateurs, 5 cycles gagnés au total, 3 clics, 3 nouvelles générations, 4 cachés), progression, `unlockAchievements` appelé à chaque tick (évaluation par séries, ≈ 0,41 µs par tick soit ≈ 7 % d'un tick, même référence si rien de neuf), `achievementMultiplier` = 1 + 0,01 × succès multiplié au bonus des brevets dans `globalMultiplier`.
- Succès définitifs, conservés au prestige ; sauvegarde v4 (`achievements`), migration v3 → v4, validation stricte.
- UI : onglet Succès (grille par catégorie, progression, cachés « ??? », total et bonus), toasts à l'obtention (4 s, 3 au plus, aucun au chargement/import), onglets sur deux lignes en largeur téléphone. Vérifié dans Chrome headless.

| Règle | Statut |
|-------|--------|
| `[BR-ACH-CATALOG]` | créée |
| `[BR-ACH-UNLOCK-TICK]` | créée, étend `[BR-ENGINE-TICK-CREDIT]` |
| `[BR-ACH-PRODUCTION-BONUS]` | créée, étend `[BR-ECO-PRODUCTION-FORMULA]` |
| `[BR-ACH-HIDDEN-MASK]` | créée |
| `[BR-ACH-UNLOCK-NOTIFY]` | créée |
| `[BR-SAVE-MIGRATE-ACHIEVEMENTS]` | créée, étend `[BR-SAVE-MIGRATE-CHAIN]` et `[BR-SAVE-FORMAT-VERSION]` |
| `[BR-PRES-RESET-SCOPE]`, `[BR-PRES-LIFETIME-EARNED]`, `[BR-ENGINE-DETERMINISM]`, `[BR-SAVE-IMPORT-STRICT]` | respectées |