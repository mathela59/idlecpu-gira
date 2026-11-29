---
id: GIRA-12
type: story
title: Socle design system et écrans du MVP
status: in-progress
parent: GIRA-1
assignee: matthieu.helary
priority: high
points: 5.0
created: '2026-11-29T19:23:08+00:00'
updated: '2026-11-29T22:21:03+00:00'
labels:
- ui
- design-system
- mvp
---

# Socle design system et écrans du MVP

Ticket fondateur « Socle design system » : tokens (thème sombre terminal / circuit imprimé), composants de base, a11y, mobile-first portrait. Puis les 6 écrans : principal, améliorations, nouvelle génération, succès, réglages, rapport de retour.

## Critères d'acceptation
- `_docs/architecture/design-system.md` renseigné.
- Jouable au pouce sur un écran de 360 px de large.

Réf. : GDD §13.
## Conception retenue (2026-11-29)

- Spec : `_docs/specs/feat-GIRA-12-ticket.md` — branche `feat/GIRA-12-design-system`.
- Design tokens en CSS natif (`src/ui/theme/tokens.css`), thème sombre unique « terminal / circuit imprimé », polices système monospace (aucune ressource externe).
- Contrôle automatisé « aucune valeur visuelle en dur » + contrastes AA des paires de tokens : test Vitest `scripts/design-tokens.test.ts` (stylelint écarté).
- Kit de composants `src/ui/kit/` (Button, Card, TabBar, ProgressBar, Badge, Segmented, Icon, Modal, Toast).
- Mobile : en-tête collant (cycles, production/s), dock bas (« Calculer » + barre d'onglets ARIA) ; desktop : deux colonnes.
- Sélecteur de quantité global ×1/×10/×100/Max (un devis par générateur et par tick).
- Nouveau domaine UI : [BR-UI-THUMB-REACH], [BR-UI-WCAG-CONTRAST], [BR-UI-KEYBOARD-FOCUS], [BR-UI-REDUCED-MOTION].
- Hors périmètre : réglage de notation (nouveau réglage sauvegardé), thème clair.
