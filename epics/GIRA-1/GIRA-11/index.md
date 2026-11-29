---
id: GIRA-11
type: story
title: Internationalisation FR / EN
status: in-progress
parent: GIRA-1
assignee: matthieu.helary
priority: high
points: 2.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T22:09:41+00:00'
labels:
- i18n
- ui
- mvp
---

# Internationalisation FR / EN

Bibliothèque i18n (svelte-i18n à confirmer), fichiers de traduction FR/EN, langue de l'appareil par défaut (repli anglais), choix dans les Réglages enregistré dans la sauvegarde, format des nombres selon la langue.

## Critères d'acceptation
- Aucun texte en dur dans les composants (contrôle automatisé).
- Toutes les clés présentes dans les deux langues (test).

Réf. : GDD §12.
## Conception retenue (2026-11-29)

- **i18n maison typée** (pas `svelte-i18n` : stores, clés non typées, dépendance `esbuild@0.19`, maintenance au ralenti) : dictionnaires `src/ui/i18n/en.ts` (référence) et `fr.ts` typé `Messages` → complétude vérifiée à la compilation et par test ; langue courante en rune.
- **Langue par défaut** : `navigator.languages` (sous-tag principal), repli anglais ; **choix dans les Réglages enregistré dans la sauvegarde** (format v5, `settings.locale`, migration v4 → v5), conservé au prestige, effacé par le hard reset.
- **Nombres et durées selon la langue** (séparateur décimal, unités de durée) ; `lang` du document mis à jour.
- **Contrôle automatisé** « aucun texte en dur » : test Vitest qui parcourt les `.svelte` et `.ts` de `src/ui`.
- Nouveau domaine **LANG** (`I18N` refusé par la grammaire des identifiants).
- Spec : `_docs/specs/feat-GIRA-11-ticket.md` — branche `feat/GIRA-11-i18n`.
