---
id: GIRA-40
type: story
title: Offre de contrat présentée dans une modale à son arrivée
status: in-progress
parent: GIRA-33
assignee: matthieu.helary
priority: high
created: '2026-12-02T10:26:09+00:00'
updated: '2026-12-02T10:30:53+00:00'
labels:
- load
- ui
---

# Offre de contrat présentée dans une modale à son arrivéeDemande du développeur (2026-12-02) : « les contrats ne se voient pas quand ils
arrivent ». L'offre n'apparaît aujourd'hui que dans le bandeau de contrat de 44 px
(`ContractBanner`, [BR-LOAD-CONTRACT-SCREEN]) ; elle passe inaperçue et expire sans
réponse.

- À l'arrivée d'une offre, une **modale** la présente : part de trafic en plus, durée,
  prime, seuil de pertes, temps restant pour répondre ; boutons **Accepter** / **Refuser**.
- Une fois l'offre traitée (acceptée, refusée, expirée), le contrat en cours reste suivi
  dans le bandeau actuel.
- Décisions du développeur (2026-12-02) :
  - **le jeu continue** pendant la modale, et le **délai de 60 s de l'offre court** ;
  - **Échap ou un clic hors de la modale la ferment sans répondre** : l'offre reste
    proposée, rappelée dans le bandeau de 44 px (Accepter / Refuser), jusqu'à son
    expiration.
- À trancher en spec :
  - comportement à une offre qui arrive pendant un autre écran (Recherche, Réglages) ;
  - comportement au retour d'une absence ([BR-ENGINE-ABSENCE-CONTRACT] : l'offre est
    déjà retirée).
- Accessibilité : focus piégé dans la modale, focus rendu à la fermeture, annonce,
  mouvement réduit, 360 px ([BR-UI-THUMB-REACH]).
- **À traiter au plus tôt**, avant les étapes interface de GIRA-35 (préavis et
  commandes de pic) : l'audit à 360 px de GIRA-35 se cale sur l'affichage de l'offre.