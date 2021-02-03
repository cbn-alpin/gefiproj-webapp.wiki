# Droit d'accès et de modification - Utilisateur
- [x] Les utilisateurs de l'application devront être authentifiés avec un compte préalablement créé par un administrateur. De plus, ils devront être dits 'actifs'. Seul la page de connexion est accessible sans authentification. _(Réunion du 6/10)_
- [x] Les administrateurs peuvent accéder à toutes les pages de l'application et peuvent tout modifier dans l'application. 
- [x] Les autres utilisateurs (rôle "consultation") n'auront qu'un accès en lecture dans l'application. La page de gestion des utilisateurs ne leur sera pas accessible. _(Réunion du 6/10)_
- [x] Un responsable projet peut, sur un de ses projets, modifier un commentaire (dédié au responsable) sur un financement de ce projet. _(Réunion du 6/10)_

# Utilisateur
- [x] Ses initiales doivent être uniques. _(Description des champs)_
- [x] Son adresse mail doit être unique.
- [x] Seuls les administrateurs peuvent voir, créer, modifier, ou désactiver un utilisateur.
- [x] Seul un administrateur peut changer les droits d'un autre utilisateur.
- [x] Par défaut, à sa création dans le système, un utilisateur doit être consultant.
- [x] Un utilisateur ne peut pas être supprimé, par contre il peut être désactivé par un administrateur.
- [x] Un utilisateur désactivé ne doit pas avoir accès à l'application (hors page de connexion).

## Responsable (un utilisateur particulier sur les projets qu'il gère)
- [x] Seuls les utilisateurs actifs peuvent être responsable sur un projet. Classer les propositions par ordre alphabétique de nom. _(Description des champs)_

# Projet
## Code
- [x] Son code doit être unique. _(Description des champs)_
- [x] Il s'agit de 5 chiffres. Les 2ers représentent l'année de création du projet, les autres un compteur. _(Description des champs & compte rendu de la réunion du 08/01/21)_

## Nom
- [x] Son nom doit être unique. _(Description des champs)_

## Statut
- [x] L'administrateur doit pouvoir modifier le statut du projet, même quand le projet est soldé.
- [x] Le statut « soldé » d’un projet doit empêcher toute modification. Néanmoins, le statut doit pouvoir être changé de manière à permettre, de manière exceptionnelle, des changements sous le statut « non soldé ». _(note d'explication 3)_

## Financements d'un projet
- [x] Un projet peut avoir plusieurs financements d'un même financeur. _(exemple d'un bilan de suivi des financements)_

# Financement
- [x] Le statut d’un financement peut passer à “soldé” même si la différence (montant du financement - somme des recettes) est supérieure à 0. _(réunion du 6/11)_
- [x] Le statut peut passer directement de “actif non totalement rattaché” à “soldé”.  _(réunion du 6/11)_

## Date limite de solde
- [x] Date limite de solde > Date arrêté ou commande. _(note d'explication 3)_

## Date de solde
- [x] La date de solde ne peut-être définie que si le **statut du financement** est à “soldé”. _(réunion du 6/11 + Description des champs)_
- [x] Date de solde > Date arrêté ou commande. _(Description des champs)_

# Recette
- [x] S’il y a 2 facturations dans l’année n pour un même contrat, les 2 facturations constituent une recette (de l’année) unique. _(note d'explication 2)_
- [x] On doit avoir somme des recettes <= montant du financement. _(Description des champs)_
- [x] Année >= date arrêté ou commande (de son financement). _(Description des champs)_

# Montant affecté
- [x] Montants affectés <= la recette correspondante. _(Description des champs)_
- [x] L'année d'affectation peut-être inférieure, égale ou supérieure à l'année de sa recette. _(cf. fichier exemple du bilan financier)_

# Financeur
- [x] Le nom doit être unique. _(Description des champs)_