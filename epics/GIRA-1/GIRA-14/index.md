---
id: GIRA-14
type: story
title: 'Android : empaquetage Capacitor et APK signé'
status: in-progress
parent: GIRA-1
priority: medium
points: 3.0
created: '2026-11-29T19:23:08+00:00'
updated: '2026-12-04T11:12:36+00:00'
labels:
- android
- mvp
---

# Android : empaquetage Capacitor et APK signé

Projet Capacitor, adaptateurs plateforme (stockage, pause/reprise), génération d'un APK release signé avec une clé propre au projet, cible Makefile de build.

## Critères d'acceptation
- APK installable sur un appareil Android ; la sauvegarde survit à la fermeture de l'app.
- La progression hors-ligne fonctionne après mise en arrière-plan.
