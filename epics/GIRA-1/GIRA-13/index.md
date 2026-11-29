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
