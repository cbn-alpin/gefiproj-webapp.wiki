# Droit d'accès et de modification - Utilisateur
- Les utilisateurs de l'application devront être authentifiés avec un compte préalablement créé par un administrateur. De plus, ils devront être dits 'actifs'. Seul la page de connexion est accessible sans authentification. _(Réunion du 6/10)_
- Les administrateurs peuvent accéder à toutes les pages de l'application et peuvent tout modifier dans l'application. 
- Les autres utilisateurs (rôle "consultation") n'auront qu'un accès en lecture dans l'application. La page de gestion des utilisateurs ne leur sera pas accessible. _(Réunion du 6/10)_
- Un responsable projet peut, sur un de ses projets, modifier un commentaire (dédié au responsable) sur un financement de ce projet. _(Réunion du 6/10)_

# Utilisateur
- Ses initiales doivent être uniques. _(Description des champs)_
- Son adresse mail doit être unique.
- Seuls les administrateurs peuvent voir, créer, modifier, ou désactiver un utilisateur.
- Seul un administrateur peut changer les droits d'un autre utilisateur.
- Par défaut, à sa création dans le système, un utilisateur doit être consultant.
- Un utilisateur ne peut pas être supprimé, par contre il peut être désactivé par un administrateur.
- Un utilisateur désactivé ne doit pas avoir accès à l'application (hors page de connexion).

## Responsable (un utilisateur particulier sur les projets qu'il gère)
- Seuls les utilisateurs actifs peuvent être responsable sur un projet. Classer les propositions par ordre alphabétique de nom. _(Description des champs)_

# Projet
- On peut supprimer un projet uniquement si celui-ci ne possède aucun financement.
- Un projet ne peut être affecter qu'à un utilisateur actif ou à un utilisateur inactif mais déjà responsable sur d'autres projets.
## Code
- Son code doit être unique. _(Description des champs)_
- Il s'agit de 5 chiffres. Les 2ers représentent l'année de création du projet, les autres un compteur. _(Description des champs & compte rendu de la réunion du 08/01/21)_

## Nom
- Son nom doit être unique. _(Description des champs)_

## Statut
- L'administrateur doit pouvoir modifier le statut du projet, même quand le projet est soldé.
- Le statut « soldé » d’un projet doit empêcher toute modification. Néanmoins, le statut doit pouvoir être changé de manière à permettre, de manière exceptionnelle, des changements sous le statut « non soldé ». _(note d'explication 3)_
- Un projet ne peut-être soldé que si tous ses financements sont soldés ; ou s'il n'en a pas.  _(réunion du 8/2)_

## Financements d'un projet
- Un projet peut avoir plusieurs financements d'un même financeur. _(exemple d'un bilan de suivi des financements)_

# Financement
- Le statut d’un financement peut passer à “soldé” même si la différence (montant du financement - somme des recettes) est supérieure à 0. _(réunion du 6/11)_
- Le statut peut passer directement de “actif non totalement rattaché” à “soldé”.  _(réunion du 6/11)_
- Année de toutes ses recettes >= date arrêté ou commande (de son financement)
- Le financement ne pourra être soldé que si la date de solde est définie. _(Mail du 3/2)_
- Il est possible de solder un financement sans date arrêté ou commande. _(réunion du 8/2)_

## Date arrêté ou commande
- Cette date est facultative. _(réunion du 2/2)_

## Date limite de solde
- Date limite de solde > Date arrêté ou commande. _(note d'explication 3)_

## Date de solde
- ~~La date de solde ne peut-être définie que si le **statut du financement** est à “soldé”. _(réunion du 6/11 + Description des champs)_~~ _(annulé dans mail du 3/2)_
- Date de solde > Date arrêté ou commande. _(Description des champs)_

## Commentaire du responsable
- Un responsable peut modifier les commentaires dédiés dans les financements de ses projets. S'il n'est pas administrateur il ne pourra modifier que cela sur ses projets. Il pourra le faire même si le financement est soldé. _(réunion du 8/2)_

# Recette
- S’il y a 2 facturations dans l’année n pour un même contrat, les 2 facturations constituent une recette (de l’année) unique. _(note d'explication 2)_
- On doit avoir somme des recettes <= montant du financement. _(Description des champs)_
- Année >= date arrêté ou commande (de son financement). _(Description des champs)_ 
Cette RG doit être vérifiée à la création/modification d'une recette ainsi qu'à la définition/modification de la date arrêté ou commande de son financement. _(réunion du 8/2)_
- Interdire les modifications (modification, suppression, ajout) sur les recettes dont le projet est soldé. _(réunion du 8/2)_

# Montant affecté
- Montants affectés <= la recette correspondante. _(Description des champs)_
- L'année d'affectation peut-être inférieure, égale ou supérieure à l'année de sa recette. _(cf. fichier exemple du bilan financier)_
- Interdire les modifications (modification, suppression, ajout) sur les affectations dont le projet est soldé. _(réunion du 8/2)_

# Financeur
- Le nom doit être unique. _(Description des champs)_
- Un financeur peut-être supprimer si seulement celui-ci n'est pas encore affecté à un financement.

# Dépense
- L'année doit être unique.

# Recette comptable
- L'année doit être unique.

# Particularités
## RG non embarquées, à développer
- Un projet ne peut-être soldé que si tous ses financements sont soldés ; ou s'il n'en a pas. _(réunion du 8/2)_

## RG non déterminées, à définir
- ~~Préciser les modalités de suppression d'un projet + autres données en cascade. _([issue n°3](../../issues/3))_~~ _(Annulé)_