---
id: GIRA-51
type: story
title: Design v2 — réhabiller les composants simples (ResourceCounter, ProcessButton,
  AbilityButton, SegmentedControl, UpgradeRow, EventBanner, BottleneckMeter)
status: in-progress
parent: GIRA-47
assignee: matthieu.helary
points: 5.0
created: '2026-12-04T16:14:51+00:00'
updated: '2026-12-04T19:17:00+00:00'
labels:
- ui
---

# Design v2 — réhabiller les composants simples (ResourceCounter, ProcessButton, AbilityButton, SegmentedControl, UpgradeRow, EventBanner, BottleneckMeter)
Adapter les composants **existants** au design v2 (pas de doublons) :

| design v2 | existant |
| --- | --- |
| ResourceCounter | en-tête d'`App.svelte` (compteur, revenus/s, débit) |
| ProcessButton | `ServeButton.svelte` |
| AbilityButton | `ActionButton.svelte` / `ActionBar.svelte` (anneau de recharge circulaire) |
| SegmentedControl | `kit/Segmented.svelte` (curseur à ressort) |
| UpgradeRow | `EquipmentRow.svelte` (+ estimation « dans 3 min », dérivée de l'état) |
| EventBanner | `LoadBanner.svelte` (+ barre de compte à rebours) |
| BottleneckMeter | `BottleneckPanel.svelte` (rayures qui défilent, verbe d'action) |

Points arbitrés (2026-12-04) :
- **Combo ×1→×10 de TRAITER** : modifie le gain du clic = logique de jeu → **exclu**
  (à proposer séparément si souhaité).
- Maintien appuyé (4 clics/s) : **accepté** (décision du 2026-12-04).
- Goulot en `danger` au lieu de `warning` : **acté** (décision du 2026-12-04).
- Navigation traitée dans la story mise en page.
