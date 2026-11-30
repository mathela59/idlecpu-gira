---
id: GIRA-24
type: story
title: Simulateur d'équilibrage adapté et recalage
status: done
parent: GIRA-16
assignee: matthieu.helary
priority: medium
points: 5.0
created: '2026-11-29T23:36:50+00:00'
updated: '2026-11-30T09:58:08+00:00'
labels:
- tooling
- eco
- refonte-llm
---

# Simulateur d'équilibrage adapté et recalage

Adapter `make simulate` au nouveau modèle : joueur de référence qui lève le goulot du moment, clics 0 / 3 / 5 par seconde, actions ponctuelles pendant les pics, prestige heuristique. Mesurer les jalons du GDD §16 et la part de requêtes perdues pendant les pics ; recaler les constantes (par remplacement de règles) jusqu'à atteindre les objectifs.

## Critères d'acceptation
- Tableau des jalons avant/après dans le GDD §16.
- Objectifs atteints à 3 clics/s, ou écart justifié.

Réf. : GDD v1.0 §16.

## Conception retenue (2026-11-30)

Spec : `_docs/specs/feat-GIRA-24-ticket.md` · branche : `feat/GIRA-24-balance-llm`.

- **Deux temps.** A (sur `main` = GIRA-19) : le simulateur. B (quand GIRA-20, 21, 22 sont
  dans `main`) : le joueur apprend les actions et les améliorations définitives, puis
  les constantes sont recalées par des règles qui remplacent.
- **Joueur de référence** `[BR-ECO-REFERENCE-PLAYER]` : chaque seconde, il lit sa ligne
  limitante (goulot du moteur en régime établi, pour une cible « marge × demande de
  base » ; ses clics comptent dans sa capacité de service), essaie chaque candidat de
  cette ligne et chaque amélioration, achète le mieux noté (crédits manquants + coût /
  apport relatif). Prestige quand il double ses brevets (ou après 12 h).
  Alternative écartée : gain de revenu marginal pur, qui se bloque sur les compléments
  (GPU sans énergie, calcul = demande).
- **Objectifs vérifiés** `[BR-ECO-BALANCE-MILESTONES]`, `[BR-LOAD-PEAK-BALANCE]` : jalons
  du GDD §16 en médiane de 5 graines à 3 clics/s ; la moitié au moins des pics ×2
  absorbés sans action, moins de la moitié des ×5. Code de sortie 1 si manqué.
- **Constat structurant** : aucun pic n'est jamais absorbé aujourd'hui, parce que la
  file expire dès qu'elle n'est pas vide. Le recalage remplacera la règle d'expiration
  (patience : seule la part de la file au-delà de ce que le débit local sert pendant le
  délai expire) et la capacité fixe de 50 requêtes (secondes de demande de base).
- Aucun champ d'état, aucune version de sauvegarde.

## Résumé de livraison

Spec archivée : `_docs/specs/archives/feat-GIRA-24-ticket.md` · Branche :
`feat/GIRA-24-balance-llm` (à jour de `main` : GIRA-20, 21 et 22 intégrés). Pas de MR (pas
de dépôt distant) : fusion locale par l'agent principal.

### Exigences réalisées

- **Simulateur refait** (`make simulate [HOURS=24] [SEEDS=5] [MARGIN=1.2]`) : joueur de
  référence sur le vrai moteur (ligne limitante lue sur le goulot en régime établi,
  essai des candidats, note « attente + amortissement », améliorations de confort,
  actions ponctuelles pendant les pics, nouveau modèle quand il double ses brevets),
  5 graines × 0 / 3 / 5 clics/s en parallèle, jalons en médiane et étendue, pertes, pics
  par classe d'amplitude, bridage, pénurie, goulot, brevets par génération ; code de
  sortie 1 si un objectif est manqué à 3 clics/s.
- **Recalage** (règles qui remplacent) : prix du token 0,01 → 0,03 crédit ; trafic
  organique 0,1 → 1 req/s ; file « patiente » : capacité = 60 s de demande de base,
  délai d'expiration 90 s, seule la part de la file au-delà de sa patience (débit × délai)
  expire. Inchangés : 40 niveaux, 39 améliorations, unité des brevets, pics, thermique.
  Aucun champ d'état, aucune version de sauvegarde (v10).
- **Tableau avant / après** dans le GDD §16.1 (3 clics/s, 24 h, médiane de 5 graines) :

| Jalon | Visé | Avant | Après |
|-------|------|-------|-------|
| GPU professionnel | < 2 min | 9,6 min | 1,8 min |
| Goulot hors Demande / Calcul | < 5 min | 7,7 min | 59 s |
| Serveur 8 accélérateurs | 10–20 min | 44,1 min | 13,6 min |
| Premier prestige rentable | 1–2 h | 4,00 h | 1,18 h |
| Cluster exascale | génération ≥ 3 | jamais | 14,2 h, génération 6 |
| Pics ×2 absorbés sans action | ≥ 50 % | 0 % | 67 % |
| Pics ×5 absorbés sans action | < 50 % | 0 % | 24 % |
| Requêtes perdues | — | 31,9 % | 6,1 % |

- `make simulate` sort 0 (7 / 7) ; `make check` vert (1 009 tests) ; `ui-audit` et
  `pwa-audit` PASS ; vérification complète PASS ; audit des identifiants vert (176).

### Règles métier

| Règle | Statut | Lien |
|-------|--------|------|
| `[BR-ECO-BALANCE-MILESTONES]` | créée | — |
| `[BR-ECO-REFERENCE-PLAYER]` | créée | — |
| `[BR-LOAD-PEAK-BALANCE]` | créée | étend `[BR-LOAD-PEAK-ABSORBED]` |
| `[BR-ECO-TOKEN-PRICE-TUNED]` | créée | remplace `[BR-ECO-TOKEN-PRICE]` (retirée) |
| `[BR-ECO-STARTER-KIT-TUNED]` | créée | remplace `[BR-ECO-STARTER-KIT]` (retirée) |
| `[BR-LOAD-QUEUE-SCALED]` | créée | remplace `[BR-LOAD-QUEUE-OVERFLOW]` (retirée) |
| `[BR-LOAD-QUEUE-PATIENCE]` | créée | remplace `[BR-LOAD-QUEUE-EXPIRE]` (retirée) |
| `[BR-ECO-BALANCER-QUEUE-TUNED]` | créée | remplace `[BR-ECO-BALANCER-QUEUE]` (retirée) |
| `[BR-LOAD-BURST-PRICE-TUNED]` | créée | remplace `[BR-LOAD-BURST-HALF-PRICE]` (retirée) |
| `[BR-PRES-PATENT-REVENUE]`, `[BR-ACH-REVENUE-BONUS]`, `[BR-PRES-RESET-INFRA]`, `[BR-ECO-CLICK-QUEUE]` | inchangées | lien « étend » re-pointé (ajouté pour le clic) vers la règle recalée |

### Points à revoir par le développeur

- **Changement de règle de la file** (le plus structurant) : l'expiration ne porte plus
  que sur la part au-delà de la patience ; une infrastructure dimensionnée tamponne les
  pics. La patience n'est pas affichée : `queuePatience(state, débit)` est exportée pour
  un repère sur la jauge de file (GIRA-23 ou suivant).
- **Délai d'expiration 90 s** (et non 60 s) décidé au contrôle final : à 60 s, 57 % des
  pics ×2 seulement étaient absorbés sans action ; à 90 s, 67 % (×5 : 24 %), jalons
  inchangés. Sur 4 h, le critère ×5 monte à 42 % avec 5 graines : à surveiller.
- **Prix × 3 et trafic organique × 10** : tous les revenus sont triplés (une requête à
  la main vaut 6 crédits) ; une partie neuve perd d'abord 90 % de ses requêtes tant que
  le joueur ne clique ni n'achète, ce qui donne son rôle au clic.
- `make simulate` (24 h) dure ≈ 2 min sur 12 cœurs (15 parties de ≈ 65 s en deux
  vagues) : au-dessus de la minute visée, consigné ; `HOURS=4` en ≈ 20 s.
- Le joueur de référence achète chaque seconde au meilleur rapport et ne s'absente
  jamais : ses temps sont une borne basse plausible.