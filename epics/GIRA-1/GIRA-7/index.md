---
id: GIRA-7
type: story
title: Sauvegarde locale versionnée, export/import, hard reset
status: done
parent: GIRA-1
assignee: matthieu.helary
priority: high
points: 3.0
created: '2026-11-29T19:23:07+00:00'
updated: '2026-11-29T21:48:06+00:00'
labels:
- save
- mvp
---

# Sauvegarde locale versionnée, export/import, hard reset

Interface de stockage (localStorage Web, @capacitor/preferences Android), sauvegarde auto toutes les 30 s et au passage en arrière-plan, format versionné avec migrations, copie de secours, export/import texte, hard reset avec double confirmation.

## Critères d'acceptation
- Une sauvegarde illisible n'écrase jamais la précédente.
- Export puis import restaure exactement l'état.
- Une sauvegarde de version N-1 se charge (test de migration).

Réf. : GDD §11. Domaine SAVE.
## Conception retenue (2026-11-29)

- Spec : `_docs/specs/feat-GIRA-7-ticket.md` — branche `feat/GIRA-7-sauvegarde-locale`.
- Document de sauvegarde JSON v2 (`STATE_VERSION = 2`) : état à plat + `savedAt` (temps « mur » injecté) ; grands nombres en texte décimal. v1 = JSON brut de `GameState`, migration v1 → v2 (`savedAt: null`).
- Moteur pur `src/engine/save.ts` : sérialisation, chaîne de migrations injectable, validation stricte par liste blanche (résultat explicite, jamais d'exception).
- Plateforme : `KeyValueStorage` asynchrone (localStorage maintenant, Capacitor Preferences avec GIRA-14), `SaveStore` avec copie de secours (rotation seulement depuis une principale lisible, texte illisible conservé à part), autosave 30 s + `visibilitychange`/`pagehide`, export base64.
- UI : onglet Réglages (export, import, hard reset avec double confirmation dans une `Modal` réutilisable par GIRA-8).
- Écartés : `savedAt` dans `GameState` (temps mur hors état de jeu), tolérance des champs inconnus, `window.confirm`.
## Résumé de livraison

Exigences réalisées (spec archivée `_docs/specs/archives/feat-GIRA-7-ticket.md`) :

- Format de sauvegarde JSON versionné v2 (`STATE_VERSION = 2`), grands nombres en texte exact (`toExactText`), horodatage « mur » `savedAt` injecté par la plateforme (`wallNow`).
- Chaîne de migrations (`MIGRATIONS`, v1 → v2) testée avec une fixture v1 et une chaîne factice v1 → v3 injectée ; version inconnue rejetée.
- Validation stricte (liste blanche, types, domaines, identifiants connus), rejet explicite sans effet.
- `KeyValueStorage` asynchrone (localStorage + mémoire, repli si stockage indisponible) ; `SaveStore` avec copie de secours (une sauvegarde illisible n'écrase jamais la précédente ; texte illisible conservé en `idlecpu.save.corrupt`).
- Autosave 30 s + `visibilitychange`/`pagehide`, sauvegarde après import et hard reset ; écritures en file.
- Export/import base64 (aller-retour exact) ; hard reset à double confirmation dans une `Modal` (sans `window.confirm`) ; onglet Réglages.
- Vérifié dans Chrome headless (rechargement, export/import, hard reset, repli sur la copie de secours).

| Règle | Statut |
|-------|--------|
| `[BR-SAVE-FORMAT-VERSION]` | créée |
| `[BR-SAVE-TRANSIENT-SKIP]` | créée |
| `[BR-SAVE-MIGRATE-CHAIN]` | créée |
| `[BR-SAVE-IMPORT-STRICT]` | créée |
| `[BR-SAVE-BACKUP-KEEP]` | créée |
| `[BR-SAVE-AUTOSAVE-PERIOD]` | créée |
| `[BR-SAVE-EXPORT-TEXT]` | créée |
| `[BR-SAVE-HARD-RESET]` | créée |
| `[BR-ENGINE-DETERMINISM]`, `[BR-ECO-CLICK-RATE-CAP]`, `[BR-ECO-START-CYCLES]` | respectées |
