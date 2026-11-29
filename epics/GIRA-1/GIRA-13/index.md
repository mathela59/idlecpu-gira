---
id: GIRA-13
type: story
title: 'PWA : manifest, service worker, installation'
status: in-progress
parent: GIRA-1
assignee: matthieu.helary
priority: medium
points: 2.0
created: '2026-11-29T19:23:08+00:00'
updated: '2026-11-29T22:43:53+00:00'
labels:
- web
- mvp
---

# PWA : manifest, service worker, installation

Manifest, icônes, service worker (jeu jouable hors connexion), installable depuis le navigateur.

## Critères d'acceptation
- Score PWA installable (Lighthouse) ; le jeu se charge sans réseau après la première visite.
## Conception retenue (2026-11-29)

- Spec : `_docs/specs/feat-GIRA-13-ticket.md` — branche `feat/GIRA-13-pwa`.
- Nouveau domaine `PWA` ; règles `[BR-PWA-INSTALLABLE]`, `[BR-PWA-OFFLINE-PLAY]`,
  `[BR-PWA-UPDATE-PROMPT]`, `[BR-PWA-NATIVE-SKIP]`.
- Service worker maison minimal (plugin Vite local qui émet `sw.js` avec la liste de
  précache et une version = empreinte du build) plutôt que `vite-plugin-pwa`/Workbox :
  aucune dépendance ajoutée. Cache « app shell » ; mise à jour en attente → bandeau
  « Nouvelle version disponible » (sauvegarde puis rechargement) ou au prochain lancement.
- Icônes générées par un script Node pur (SVG + PNG 180/192/512 + maskable) depuis les tokens.
- Non enregistré hors production / hors HTTP(S) / dans Capacitor natif.
- Lighthouse n'a plus de catégorie PWA (v12+) : vérification par `make pwa-audit`
  (CDP : erreurs d'installabilité, manifeste, service worker, rechargement hors connexion, mise à jour).

## Résumé de livraison

**GIRA-13 — PWA : manifeste, service worker, installation** (`feat/GIRA-13-pwa` → `main`)

Réalisé :
- Manifeste `public/manifest.webmanifest` (idlecpu, standalone, portrait, couleurs = tokens
  `--color-bg` / `--color-bg-raised`, adresses relatives), icônes générées par
  `scripts/pwa/icons.ts` (`make icons`) : SVG + PNG 180/192/512 + maskable 512.
- Service worker maison émis au build (plugin Vite local, précache de toute la version,
  version = empreinte du build), cache « app shell » ; aucune dépendance ajoutée.
- Mise à jour : bandeau « Nouvelle version disponible » (Mettre à jour = sauvegarde puis
  rechargement ; Plus tard = au prochain lancement) ; seuls les anciens caches sont supprimés.
- Pas d'enregistrement hors production / hors HTTP(S) / dans Capacitor natif.
- `make pwa-audit` (Chrome headless, CDP) : manifeste sans erreur, aucune erreur
  d'installabilité, service worker contrôlant la page, rechargement serveur arrêté +
  réseau coupé, mise à jour avec partie conservée — PASS.
- Écart : Lighthouse n'a plus de catégorie PWA (v12+) → contrôles CDP équivalents.

| Règle | Statut | Lien |
|-------|--------|------|
| `[BR-PWA-INSTALLABLE]` | créée | — |
| `[BR-PWA-OFFLINE-PLAY]` | créée | — |
| `[BR-PWA-UPDATE-PROMPT]` | créée | — |
| `[BR-PWA-NATIVE-SKIP]` | créée | — |
| `[PIT-PWA-CACHE-VARY]` | piège créé | lié à `[BR-PWA-OFFLINE-PLAY]` |
| `[BR-SAVE-*]`, `[BR-LANG-CATALOG-COMPLETE]`, `[BR-UI-*]` | respectées | — |
