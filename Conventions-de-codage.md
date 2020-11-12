# Langue
- **Entités métier** : elles seront nommée en français pour éviter les ambiguïtés avec le métier ; cf. [lexique](./Lexique) pour les correspondances.
- **Commentaires** : seront en français.
- Le reste du **code** : sera en anglais.
- Les commentaires pour les **commits** : en français ou en anglais.

# Bonnes pratiques
- Utiliser la **CLI d'Angular**.
- **Respecter la structure** fournie par l'équipe.
- Suivre ces **recommandations** : [coder proprement](https://drive.google.com/file/d/1HM8CxBwhMtLN5msqiGhsFgY_Z8h8BgIu/view?usp=sharing).
- Ne *commiter* que lorsque votre **code compile** et avec des tests unitaires *au vert* ; ou indiquer le dans le commentaire du *commit*.
- Effectuer des **tests unitaires**, au moins pour les parties critiques.

# Git
L'équipe gère les branches en suivant le modèle **GitFlow**, en se limitant aux branches `master`, `develop` et des branches `feature/<id Jira>_..`. [Mémo](https://danielkummer.github.io/git-flow-cheatsheet/index.fr_FR.html)

Gestion de sa branche : EN CONSTRUCTION
- (pt1) Création de sa branche de feature : `git flow feature start <id Jira>_..`
- (pt2) Dév -> commit(s) -> pt2 ou pt3
- (pt3) Régulièrement : mise à jour de Develop (`git develop`) -> rebase votre branche de feature -> gérer conflits (résolve + commit) -> pt4
- (pt4) Pousser sa branche -> pt2 ou pt5
- (pt4) Fin du développement : nettoyer ses commits (wip, ...) `git rebase -i` -> `git flow feature finish <id Jira>_..` -> pousser develop `git push`