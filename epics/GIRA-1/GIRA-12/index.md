---
id: GIRA-12
type: story
title: Socle design system et écrans du MVP
status: done
parent: GIRA-1
assignee: matthieu.helary
priority: high
points: 5.0
created: '2026-11-29T19:23:08+00:00'
updated: '2026-11-29T22:42:33+00:00'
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
## Résumé de livraison

Spec archivée : `_docs/specs/archives/feat-GIRA-12-ticket.md` — branche `feat/GIRA-12-design-system` (merge local dans `main`, pas de remote).

**Exigences réalisées**
- Design tokens CSS natifs (`src/ui/theme/tokens.css`) : couleurs, typographie, espacements, rayons, lueurs, durées, tailles, z-index ; thème sombre unique « terminal / circuit imprimé » ; styles de base (`base.css` : focus visible, mouvement réduit).
- Contrôle automatisé `scripts/design-tokens.test.ts` : aucune valeur visuelle en dur dans les `<style>` de `src/ui`, tokens employés définis, contrastes WCAG AA des paires de couleurs, socle a11y.
- Kit `src/ui/kit/` : Button, Card, TabBar (ARIA tabs), ProgressBar, Badge, Segmented (groupe radio), Icon, Modal (focus retenu / rendu), Toast ; consigné dans `architecture/design-system.md`.
- 6 écrans refondus + modale de confirmation, toast, avis de sauvegarde ; mobile 360 px (en-tête collant, dock bas « Calculer » + onglets), desktop deux colonnes ; quantité d'achat commune ×1/×10/×100/Max ; « À propos » dans les Réglages.
- Audit navigateur `make ui-audit` (Chrome headless, CDP) : 360 px sans débordement, cibles ≥ 44 px, clavier, mouvement réduit, charge ; 48 captures FR/EN relues.
- Docs : `design-system.md`, `frontend-rules.md` + feuilles ui/eco/pres/ach/engine/save/lang, `technical-rules/ui.md`, domaine UI, GDD §13, glossaire.
- Hors périmètre : réglage de notation (nouveau réglage sauvegardé), thème clair.

**Règles métier**

| Règle | Statut |
|-------|--------|
| `[BR-UI-THUMB-REACH]` | créée |
| `[BR-UI-WCAG-CONTRAST]` | créée |
| `[BR-UI-KEYBOARD-FOCUS]` | créée |
| `[BR-UI-REDUCED-MOTION]` | créée |
| `[BR-ACH-UNLOCK-NOTIFY]`, `[BR-ENGINE-RETURN-REPORT]`, `[BR-SAVE-HARD-RESET]`, `[BR-PRES-PRESTIGE-UNLOCK]`, `[BR-ACH-HIDDEN-MASK]`, `[BR-ECO-UPGRADE-UNLOCK]`, `[BR-ECO-BULK-COST]`, `[BR-ECO-BUY-MAX]`, `[BR-LANG-CATALOG-COMPLETE]` | respectées |
