## Motivations
L'application développée utilise de nombreux tableaux pour présenter/manipuler diverses données. Nous avons faits le choix d'utiliser un composant générique afin de gérer ses différents tableaux. Cela implique, une phase de configuration pour assurer le bon fonctionnement des différents tableaux issus du tableau générique.

## Fonctionnement
Un système d'entrées / sorties est mis en place afin que toutes les modifications du tableaux soient géré par le composant parent (celui qui appel le tableau générique). <br>
<br>
Le tableau permet les actions suivantes: création, modification, suppression, sélection, navigation, trie. <br>
<br>
Pour chaque actions un événement est déclenchée qui se traduit pas une sortie du tableau générique vers son composant parent. <br>
<br>
Lorsque la configuration est modifié par le composant parent, le tableau se met à jour. <br>
<br>
Le tableau gère les champs suivants: nombre, texte, date, monnaie positive (euro), monnaie positive et négative, booléen, select box et zone de texte. <br>
<br>
Chaque ligne du tableau possède un état: lecture, écriture ou création. <br>
Si la ligne est mode en lecture alors les champs (input/checkbox) sont désactivé sinon les champs (input/checkbox) sont activés

### Entrées
* ##### `title`: indique le nom du tableau
* ##### `options`: indique les options du tableau (cf plus bas pour plus de détails)
* ##### `isReadOnly`: indique que la seule action possible est la navigation (si la fonction `navigationUrlFt` est défini par le parent dans `options` et que `showActions = true`)
* ##### `showActions`: indique si la colonne actions est affiché dans le tableau
* ##### `showDeleteAction`: indique si l'action de suppression est autorisé
* ##### `showChangePwdAction`: indique si l'action de changement de mot de passe est autorisé
* ##### `showCreateAction`: indique si l'action de création est autorisé
* ##### `showEditAction`: indique si l'action d'édition est autorisé
* ##### `canSelect`: indique si la sélection d'une ligne est autorisé 
* ##### `selectedRow`: indique la ligne a sélectionné


#### Zoom sur `options`: 
L'objet `options` permet de configurer le tableau selon les données que l'on veut afficher.
* ##### `dataSource`: indique les données à afficher (array)
* ##### `defaultEntity`: indique les données par défaut utilisé lors de la création d'une entité. <br> Par exemple, avec `defaultEntity: {prenom: 'Fantomas'}` lorsque l'on va créer une nouvelle entité dans le tableau, la valeur par défaut pour `prenom` sera `Fantomas`.
* ##### `entityTypes`: indique le type de l'entité et sa configuration chacune de ses propriétés (cf plus bas pour plus de détails)
* ##### `idPropertyName`: indique le nom de la propriété qui correspondant à l'id de l'entité; <br> Ce paramêtre est **obligatoire** pour pouvoir sélectionné la bonne entité dans le tableau
* ##### `entitySelectBoxOptions`: indique les options de chaque `SelectBox` associè à une propriété de l'entité. <br> Par exemple, avec `dataSource: [{prenom: 'Marc', genre: 'Homme'}, {prenom: 'Sophie', genre: 'Femme']` on peut indiquer que le genre peut avoir seulement 2 valeurs possibles en rajoutant: `entitySelectBoxOptions: [{name: 'genre', values: [{id: 'Homme', label: 'Homme'}, {id: 'Femme', label: 'Femme'}]}]` (et avoir indiqué dans `entityTypes` que la proriété `genre` est de type `SELECTBOX`
* ##### `entityPlaceHolders`: indique chaque `placeholders` (associè à une propriété de l'entité) à affiché lors de la création d'une entité. <br> Par exemple, avec `entityPlaceHolders: [{name: 'prenom', value: 'Ex: Romane'}]`
* ##### `sortName`: indique le nom de la **colonne** à trié par défaut
* ##### `sortDirection`: indique le sens du trie par défaut
* ##### `navigationUrlFt`: indique un lien de navigation. Il faut définir un callback retournant une URL.
* ##### `readOnlyFt`: indique si la propriété de l'entité est en lecture seule (le champ est désactivé)
* ##### `readOnlyPropertyFt`: indique si la colonne (correspondante à la propriété en paramètre) de l'entité est en lecture seule  (le champ est désactivé)

#### Zoom sur `entityTypes`: 
L'objet `entityTypes` permet de configurer divers comportement pour chaque propriété de l'entité.
* ##### `name`: indique le nom de la colonne
* ##### `type`: indique le type de la colonne (nombre, monnaie, booléen, ...)
* ##### `code`: indique le nom de la propriété
* ##### `sortEnabled`: indique si le trie est possible sur le colonne
* ##### `disableEditing`: indique si le champ est désactivé lors d'une édition ou d'une création
* ##### `tooltipHeader`: indique le message à afficher lorsqu'on survol le header de la colonne
* ##### `isMandatory`: indique si le champ est obligatoire (affiche une étoile rouge)

### Sorties
* ##### `changePwdEvent`: émet un événement avec l'entité ciblé en paramètre et une callback pour gérer les erreurs, lors du changement du mot de passe
* ##### `editEvent`: émet un événement avec l'entité ciblé en paramètre et une callback pour gérer les erreurs, lors de l'édition
* ##### `createEvent`: émet un événement avec l'entité ciblé en paramètre et une callback pour gérer les erreurs, lors de la création
* ##### `deleteEvent`: émet un événement avec l'entité ciblé en paramètre et une callback pour gérer les erreurs, lors de la création
* ##### `selectEvent`: émet un événement avec l'entité ciblé en paramètre lors de la sélection
* ##### `sortEvent`: émet un événement lorsqu'on veut trier une colonne
* ##### `startAction`: émet un événement lorsqu'on commence à créer ou éditer une entité
* ##### `endAction`:  émet un événement lorsqu'on termine la création ou l'édition d'une entité

### Services
* ##### `GenericTableService`: regroupe des fonctions utiles au tableau générique
* ##### `GenericTableErrorService`: regroupe les fonctions pour gérer les erreurs spécifié dans la callback de retour (editEvent / createEvent / deleteEvent)
* ##### `GenericTableTypeService`: regroupe les fonctions pour identifié le type de la propriété (texte, nombre, monnaie, ...)

### Initialisation
Lors de l'initialisation du tableau (la première fois ou lorsque la configuration change), une **copie** des données sources est effectués. <br> Cette **copie** permet de casser la référence entre les données du composant parent et les données du tableau. Ainsi, lorsqu'on modifie sans valider une entité, les données du composant parent ne seront pas affecté. <br>
Ensuite, on crée l'objet (`genericTableEntities`) qui va gérer le tableau générique grâce aux données source fournis. <br>
Et une **copie** de cet objet (`genericTableEntitiesCopy`) est effectué afin de gérer les cas d'annulation lors d'une édition ou d'une création (il faut retrouver l'ancienne valeur)


