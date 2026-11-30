---
id: GIRA-17
type: story
title: 'Moteur : crédits, cinq lignes d''équipement, paliers et sauvegarde v6'
status: done
parent: GIRA-16
assignee: matthieu.helary
priority: highest
points: 8.0
created: '2026-11-29T23:36:49+00:00'
updated: '2026-11-30T00:42:02+00:00'
labels:
- eco
- save
- refonte-llm
---

# Moteur : crédits, cinq lignes d'équipement, paliers et sauvegarde v6

Remplacer cycles et générateurs par les crédits et les cinq lignes d'équipement (Calcul, Mémoire, Énergie, Refroidissement, Clients), chacune de 8 niveaux, avec coûts, dévoilement, paliers ×2 et achat groupé. Kit de départ. Débit **provisoire** : `min(calcul, demande de base)` en tokens, revenu au prix de 0,01 crédit/token (les contraintes mémoire/énergie/chaleur et le hasard arrivent avec les tickets suivants). Sauvegarde v6 : les sauvegardes v1–v5 sont mises de côté, partie neuve, message. Écran Infrastructure avec sélecteur de ligne. Les mécaniques dépendantes (améliorations, prestige, succès, hors-ligne, clic) sont adaptées a minima pour rester jouables, leur refonte complète vient ensuite.

## Critères d'acceptation
- Plus aucune notion de cycle ni de générateur dans le code, l'UI et les dictionnaires.
- Coûts, dévoilement, paliers et achat groupé conformes au GDD §5, pour les 5 lignes.
- Une sauvegarde v5 se « met de côté » sans perte et une partie neuve démarre.
- Les règles du paradigme « cycles » devenues fausses sont remplacées (lien Remplace / Remplacée par), jamais réécrites.

Réf. : GDD v1.0 §3, §5, §14. Domaines ECO, SAVE.
## Conception retenue (2026-11-30)

- Spec : `_docs/specs/feat-GIRA-17-ticket.md` — branche `feat/GIRA-17-credits-equipment`.
- Table unique de 40 niveaux d'équipement (`ligne-niveau`), apport + consommation en unités de base (W, octets, tok/s, req/s) ; kit de départ en constante (seuls les 10 crédits sont dans l'état) ; paliers ×2 sur l'apport seulement.
- Débit provisoire `min(calcul, demande × 200)`, revenu 0,01 cr/token × (brevets × succès) ; statistique tokens servis.
- Clic conservé : une requête virtuelle (200 tokens + cache de prompts) en attendant la file (GIRA-18/20). Améliorations gardées : Overclocking GPU, Décodage spéculatif, Cache de prompts. Succès : catalogue provisoire de 39. Prestige sur crédits gagnés (unité 1e9).
- Sauvegarde v6 : v1–v5 mises de côté (`idlecpu.save.legacy[.backup]`), partie neuve, langue reprise, import v1–v5 refusé.
- Écran Infrastructure avec sélecteur de ligne ; en-tête crédits / revenus / débit / demande. Simulateur réduit à un rapport informatif (GIRA-24).
- Écarté : une table et des fonctions par ligne (duplication) ; migration v5 → v6 (GDD §14 : non convertie).
## Résumé de livraison

**GIRA-17 — Moteur : crédits, cinq lignes d'équipement, paliers et sauvegarde v6** · branche `feat/GIRA-17-credits-equipment` → `main` · labels eco, save, refonte-llm.

### Résumé
- Crédits (`cr`) et tokens servis remplacent cycles et générateurs (moteur, UI, dictionnaires ; seules restent les fixtures v1–v5 des tests de sauvegarde).
- 5 lignes × 8 niveaux (GDD §5.1–5.5) dans une table unique, apport **et** consommation en unités de base (W, octets, tok/s, req/s) ; kit de départ ; dévoilement à 50 % ; paliers ×2 sur l'apport seulement ; achat ×1/×10/×100/Max commun aux 5 lignes.
- Débit provisoire `min(calcul, demande × 200)`, revenu 0,01 cr/token × (brevets × succès) ; tick, hors-ligne (débit × durée) et rapport de retour (crédits + tokens) adaptés.
- Mécaniques dépendantes a minima : clic « Traiter » = une requête (200 tokens) + cache de prompts ; améliorations Overclocking GPU / Décodage spéculatif / Cache de prompts ; prestige sur crédits gagnés (unité 1e9) ; 39 succès provisoires.
- Sauvegarde v6 : v1–v5 mises de côté sans perte (`idlecpu.save.legacy[.backup]`), partie neuve sauvegardée, avis, langue reprise ; import v1–v5 refusé ; hard reset efface les mises de côté.
- UI : écran Infrastructure (sélecteur de ligne, synthèse kit + consommation, effet d'un exemplaire), en-tête crédits / revenus / débit / demande ; `make ui-audit` et `make pwa-audit` PASS (audit renforcé : fenêtre visible, piège `[PIT-UI-LAYOUT-WIDEN]`).
- Simulateur réduit à un rapport informatif (à refaire en GIRA-24).

### Règles métier
| Règle | Statut | Lien |
|-------|--------|------|
| `[BR-ECO-GPU-TABLE]`, `[BR-ECO-MEMORY-TABLE]`, `[BR-ECO-POWER-TABLE]`, `[BR-ECO-COOLING-TABLE]`, `[BR-ECO-CLIENT-TABLE]` | créées | remplacent `[BR-ECO-GENERATOR-TABLE-TUNED]` |
| `[BR-ECO-LINE-TOTAL]`, `[BR-ECO-TOKEN-PRICE]`, `[BR-ECO-TOKENS-SERVED]` | créées | — |
| `[BR-ECO-STARTER-KIT]`, `[BR-ECO-CREDITS-EARNED]`, `[BR-ECO-EQUIPMENT-REVEAL]`, `[BR-ECO-EQUIPMENT-COST]`, `[BR-ECO-MAX-AFFORDABLE]`, `[BR-ECO-EQUIPMENT-PURCHASE]`, `[BR-ECO-MILESTONE-OUTPUT]`, `[BR-ECO-THROUGHPUT-INTERIM]`, `[BR-ECO-CLICK-REQUEST]`, `[BR-ECO-UPGRADE-CATALOG]`, `[BR-ECO-UPGRADE-BUY-CREDITS]`, `[BR-ECO-OVERCLOCK-GPU]`, `[BR-ECO-SPECULATIVE-DOUBLE]`, `[BR-ECO-PROMPT-CACHE-BONUS]` | créées | remplacent START-CYCLES, EARNED-TRACK, GENERATOR-REVEAL, COST-GROWTH, BUY-MAX, PURCHASE-ATOMIC, MILESTONE-DOUBLE, PRODUCTION-FORMULA, CLICK-GAIN, UPGRADE-TABLE, UPGRADE-PURCHASE, OVERCLOCK-TRIPLE, PIPELINE-DOUBLE, CACHE-CLICK-BONUS |
| `[BR-ECO-BALANCE-TARGETS]`, `[BR-ECO-BALANCE-STRATEGY]` | retirées sans successeur | GIRA-24 |
| `[BR-ENGINE-TICK-REVENUE]`, `[BR-ENGINE-OFFLINE-INTERIM]`, `[BR-ENGINE-RETURN-CREDITS]` | créées | remplacent TICK-CREDIT, OFFLINE-GAIN, RETURN-REPORT |
| `[BR-PRES-PATENT-CREDITS]`, `[BR-PRES-PATENT-REVENUE]`, `[BR-PRES-RESET-INFRA]`, `[BR-PRES-LIFETIME-CREDITS]`, `[BR-PRES-UNLOCK-CREDITS]` | créées | remplacent PATENT-GAIN-TUNED, PATENT-BONUS, RESET-SCOPE, LIFETIME-EARNED, PRESTIGE-UNLOCK-TUNED |
| `[BR-ACH-CATALOG-LLM]`, `[BR-ACH-REVENUE-BONUS]`, `[BR-ACH-TICK-UNLOCK]` | créées | remplacent CATALOG, PRODUCTION-BONUS, UNLOCK-TICK |
| `[BR-SAVE-LEGACY-SETASIDE]` | créée | remplace MIGRATE-CHAIN / -PRESTIGE / -ACHIEVEMENTS / -SETTINGS ; étend HARD-RESET |
| `[BR-SAVE-FORMAT-CREDITS]`, `[BR-SAVE-VALIDATE-EQUIPMENT]` | créées | étend FORMAT-VERSION ; remplace IMPORT-STRICT |
| `[BR-LANG-UNIT-LOCALE]` | créée | étend `[BR-LANG-FORMAT-LOCALE]` |
| `[PIT-UI-LAYOUT-WIDEN]` | piège créé | `[BR-UI-THUMB-REACH]` |

Vérification : `sdd-verify-full` PASS (508 tests, types, lint, audit des identifiants, coherence-checker). Revue : aucune (revue différée, mode autonome). Pas de remote : aucun push.
