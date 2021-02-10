# Langue
- **Entités métier** : elles seront nommée en français pour éviter les ambiguïtés avec le métier ; cf. [lexique](./Lexique) pour les correspondances.
- **Commentaires** : seront en français.
- Le reste du **code** : sera en anglais.
- Les commentaires pour les **commits** : en français ou en anglais.

# Bonnes pratiques
- Utiliser la **CLI d'Angular**.
- **Respecter la structure** fournie par l'équipe.
- Suivre ces **recommandations** : [coder proprement](https://drive.google.com/file/d/1HM8CxBwhMtLN5msqiGhsFgY_Z8h8BgIu/view?usp=sharing), [plaquette écoconception](https://drive.google.com/file/d/1BFwBlmJV87ty7WYw-el4vfWyjGTiMMTk/view?usp=sharing).
- Ne *commiter* que lorsque votre **code compile** et avec des tests unitaires *au vert* ; ou indiquer le dans le commentaire du *commit*.
- Effectuer des **tests unitaires**, au moins pour les parties critiques. Les vérifier avant de *merger* sur `develop` : `ng test`.
- Utiliser régulièrement la commande de nettoyage automatique/vérification du code : `npx tslint src/**/*.ts --fix` et `ng lint --fix`.

# Git
L'équipe gère les branches en suivant le modèle **GitFlow**, en se limitant aux branches ~~`master`~~ `main` (nous utilisons la branche initiale, pour la production), `develop` et aux branches de développement des features `feature/<id Jira>_..`. [Mémo](https://danielkummer.github.io/git-flow-cheatsheet/index.fr_FR.html)

Gestion de sa branche :
- (pt1) Création de sa branche de feature : `git flow feature start <id Jira>_..`
- (pt2) Développement -> commit(s) **si compile** (et si possible avec des tests unitaires OK) -> pt2 ou pt3
- (pt3) Régulièrement, **récupérer les modifications depuis develop** : mise à jour de develop `git checkout develop`, `git pull` -> rebase sur feature (pour garder un historique *propre* et avoir une branche partant sur du code *à jour*) `git checkout feature/<id Jira>_..`, `git rebase develop` -> gérer conflits (resolve + commit) -> pt4
- (pt4) Pousser sa branche sur le repo distant `git push` -> pt2 ou pt5
- (pt5) Fin du développement : nettoyer ses commits (wip, ...) `git rebase -i` (notamment `reword` et `fixup`) -> merge dans develop (etc.) `git flow feature finish <id Jira>_..` 
- (pt6) Pousser develop sur le repo distant `git push`

Attention : **jamais de rebase sur develop, ou master** ! Le pt4 doit se faire après un rebase (ou sans rebase), pas avant, sinon, ensuite, il faudra forcer le push (`-f`). Bonne pratique : beaucoup de commits et quelques pushs.  
Note : si vous êtes **plusieurs à travailler sur une même branche de feature**, alors il faudra récupérer le code de ses camarades via un rebase `git pull --rebase=preserve`, avant de pouvoir pousser sa branche.

Commandes dans l'éditeur de `git rebase -i` :
- `pick` : mode par défaut, ne fait rien.
- **`reword`** : permet de changer le commentaire sur 1 commit. *(après fermeture de l'éditeur)*
- `squash` et **`fixup`** : fusion de 2 commits (la ligne avec la commande, avec la ligne qui la précède). Note : `squash` fusionne aussi les commentaires ; à éviter. *(après fermeture de l'éditeur)*
- `edit` : découpe 1 commit. *(après fermeture de l'éditeur)*
- pour supprimer 1 commit, il suffit de supprimer la ligne. *(après fermeture de l'éditeur)*
- pour changer l'ordre des commits, il suffit de déplacer leur ligne. Attention : à éviter ! *(après fermeture de l'éditeur)*

Ces modifications seront exécutées après sauvegarde et fermeture de l'éditeur.