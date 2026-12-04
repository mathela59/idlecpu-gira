---
id: GIRA-46
type: epic
title: Sortir les tickets gira dans un dépôt séparé (idlecpu-gira) monté en sous-module
  projet-gira
status: review
created: '2026-12-04T11:03:22+00:00'
updated: '2026-12-04T11:03:22+00:00'
labels:
- chore
- gira
---

# Sortir les tickets gira dans un dépôt séparé (idlecpu-gira) monté en sous-module projet-gira

Les tickets gira quittent le dépôt applicatif `mathela59/idlecpu` pour vivre dans
le dépôt séparé `mathela59/idlecpu-gira`, monté en sous-module git dans `projet-gira/`.

- Suppression du répertoire `.gira/` du dépôt applicatif
- Ajout de `.gira-path` pointant vers `projet-gira`
- `_docs/sdd-config.md` : source de tickets déclarée `gira`

Réalisé dans la PR https://github.com/mathela59/idlecpu/pull/12 (branche `chore/gira-submodule`).
