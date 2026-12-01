---
id: GIRA-33
type: epic
title: 'Challenge et interaction : des décisions et des enjeux'
status: in-progress
assignee: matthieu.helary
created: '2026-12-01T14:09:07+00:00'
updated: '2026-12-01T14:11:18+00:00'
---

# Challenge et interaction : des décisions et des enjeux
Demande du développeur (2026-12-01) : « le jeu est "plat", pas assez de challenge et
d'interaction ». Diagnostic (GDD) :

- **Le jeu décide pour le joueur** : le tableau de bord dit « quoi acheter » (§9.3) ;
  chaque équipement remplace le précédent ; la recherche s'achète du moins cher au plus
  cher sans y perdre (§16).
- **Aucun enjeu** : goulot doux, une requête perdue ne coûte rien (§8.2), l'absence n'est
  jamais pénalisée (§1) ; seule la réputation varie un peu.
- **Interactions réflexes** : pendant un pic, on clique ou on lance une action dès
  qu'elle est prête ; aucun préavis, donc rien à anticiper ; tous les pics se ressemblent.
- **Contrats non rentables** : le joueur de référence les refuse tous à marge ×1,2
  (GIRA-32, étape 5).
- **Générations identiques** : chaque nouveau modèle rejoue la même suite d'achats.

Retenu : les six pistes A à F. Ordre conseillé : F (GIRA-34, correctif rapide), A
(GIRA-35), C (GIRA-36), puis B (GIRA-37), D (GIRA-38), E (GIRA-39). La piste E revient
sur des décisions du GDD (§17 pannes matérielles et marché hors périmètre ; §18 goulot
doux, sans casse) : ce revirement doit être acté dans le GDD avant la spec, comme pour la
réputation (GIRA-27). GIRA-30 avait écarté les pics typés et le choix d'architecture du
modèle : GIRA-35 et GIRA-38 les reprennent.