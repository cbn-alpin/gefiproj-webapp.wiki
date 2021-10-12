# Lexique métier 
## Entités
- **Projet** [*project*] : travaux réalisés par le conservatoire pour un sujet donné. Ils sont financés par des **financeurs** qui amènent un ou plusieurs **financements** par le biais de **recettes** financières **affectées** aux phases de ces travaux.
- **Financement** [*funding*] _(réf. : "Appli CBNA - Note d'explication")_ : correspond à une **commande d'un financeur** avec lequel une convention est établie. Un projet peut comporter plusieurs financements.
- **Financeur** [*funder*] : organisme fournissant un financement à un projet.
- **Recette** / affectation comptable [income] : total des **encaissements/facturations** (prévisionnels ou effectifs) **sur une année de réception** vis-à-vis d’un financement. Un financement pourra donner lieu à plusieurs recettes et chaque recette peut comporter plusieurs encaissements.
- **Montant affecté** / **affectation** / affectation financière [*allocated amount*]: correspond aux **répartitions d’un financement sur l’activité réelle pour une année** donnée. Il pourra y avoir plusieurs affectations pour une recette.
- **Dépense** [spending] : total des dépenses sur une année. Il s’agit d’une valeur monétaire sans chiffre après la virgule. Cette donnée est exploitée dans le bilan "suivi des bilans financiers".
- **Entrées/sorties** _(réf. : Réf2 + Réf3)_ : recettes annuelles à appliquer dans des affectations, sur la même année ou sur une année différente. Chaque enregistrement est composé d'une année de recette, de son année d'affectation et d'un montant. Cela permet d'injecter des affectations antérieures à la mise en production de l'application. Cette donnée est exploitée dans le bilan "suivi des bilans financiers".
- **Recette comptable** _(réf. : Réf4)_ : recette définie par CBNA pour une année donnée. Avant le solde comptable de l’année, le montant correspond à la somme des recettes de cette année. Après le solde comptable de l’année, il correspond aux recettes comptables réelles et doit être figé. Chaque enregistrement est composé de l'année où appliquer la recette et de son montant. Cette donnée est exploitée dans le bilan "suivi des bilans financiers".
- **Historique** _(réf. : Réf3)_ : archivage des actions réalisées sur les éléments suivants : projets, financements, recettes et montants affectés. Trace le "quand", le "par qui" (utilisateur), le "sur quoi" (quelle table) et indique le type de modification (ajout, suppression, modification). Nul besoin toutefois de garder les valeurs antérieures.

## Statuts
- **Projet soldé** / **Financement soldé** _(réf. : Réf1)_ : cela correspond précisément au titrage de la dernière recette d’un financement. On peut donc dire que **le projet, son activité et son financement sont clos**.
- **Financement** _(réf. : Réf1)_ : l’année d’affectation comptable correspond à l’année d’encaissement dans 95 % des cas. Mais il reste possible de rattacher comptablement une recette à une année différente de celle de l’encaissement. D’où 3 statuts pour un financement :
    - Financement **actif non totalement rattaché** (ANTR) : il reste une ou plusieurs recettes à facturer.
    - Financement **actif totalement rattaché** (ATR) : toutes les recettes sont facturées et rattachées comptablement à une année mais au moins une recette n’est pas encaissée. Il y aura donc des titres de régularisation à réaliser.
    - Financement **soldé** : Tous les titres sont réalisés.

## Lexique
- **Titrage** _(réf. : Réf1)_ : acte comptable qui **enregistre une recette et qui la rend quasi-définitive** (il y a toujours possibilité d’annuler un titre de recette mais c’est à éviter) **même si la recette n’est pas encaissée**.
Concrètement, lorsqu’il s’agit d’une facture de prestation, la recette est titrée en même temps que la facturation (et donc avant encaissement). Lorsqu’il s’agit d’une demande d’acompte ou de solde pour une subvention, la recette est titrée à l’encaissement.

### Financement 
- La **date de solde** d'un financement est la date effective où ce financement est considéré comme soldé.
- La **date limite de solde** d’un financement est la date de solde prévisionnelle, en début du financement.
- Le **numéro de titre** est un nombre de 0 à 100. “Titre” signifie recette/encaissement. Note : dans certains cas l’encaissement ne sera pas effectif.

### Financeur
- Nom : "sigle" ou "libéllé simplifié" du financeur.
- Ref de l'arrêté attributif : libellé du financeur tel que écrit dans l'arrêt attributif.

## Références
- Réf1 : [Document issu du mail de Bertrand L. du 2/10/20](https://drive.google.com/file/d/18pTXInyc4iEQWEBs10Opmp3kUzs1so28/view?usp=sharing)
- Réf2 : [Note d'explication n°3](https://drive.google.com/file/d/1b5KxsA24kuBbDK4Am7Ua3eavnXgH1fai/view?usp=sharing)
- Réf3 : [Compte rendu de la réunion du 14/10/20](https://docs.google.com/document/d/1VzwZbz14MbLW4Dw9oCrQsNbDnTKqowiK/edit?usp=drive_web&ouid=104093839602007923803&rtpof=true).
- Réf4 : [Compte rendu de la réunion du 08/01/21](https://docs.google.com/document/d/1bE7QXlxG841vNQhNxoNIH043K-ePK3gB/edit?usp=drive_web&ouid=104093839602007923803&rtpof=true).
