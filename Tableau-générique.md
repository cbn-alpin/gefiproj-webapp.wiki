## Motivations
L'application développée utilise de nombreux tableaux pour présenter/manipuler diverses données. Nous avons fait le choix d'utiliser un composant générique afin de gérer ses différents tableaux. Cela implique, une phase de configuration pour assurer le bon fonctionnement des différents tableaux issus du tableau générique.

## Fonctionnement
Un système d'entrées / sorties est mis en place afin que toutes les modifications du tableaux soient gérées par le composant parent (celui qui appelle le tableau générique). <br>
<br>
Le tableau permet les actions suivantes : création, modification, suppression, sélection, navigation, trie. <br>
<br>
Pour chaque action un événement est déclenché qui se traduit pas une sortie/notification du tableau générique vers son composant parent. <br>
<br>
Lorsque la configuration est modifiée par le composant parent, le tableau se met à jour. <br>
<br>
Le tableau gère les champs suivants : nombre, texte, date, monnaie positive (euro), monnaie positive et négative, booléen, select box et zone de texte. <br>
<br>
Chaque ligne du tableau possède un état : lecture, écriture ou création. <br>
Si la ligne est en mode lecture alors les champs (input/checkbox) sont désactivés sinon les champs sont activés.

### Entrées
* ##### `title`: indique le nom du tableau
* ##### `options`: indique les options du tableau (cf. plus bas pour plus de détails)
* ##### `isReadOnly`: indique que la seule action possible est la navigation (si la fonction `navigationUrlFt` est défini par le parent dans `options` et que `showActions = true`)
* ##### `showActions`: indique si la colonne des actions est affichée dans le tableau
* ##### `showDeleteAction`: indique si l'action de suppression est autorisée
* ##### `showChangePwdAction`: indique si l'action de changement de mot de passe est autorisée
* ##### `showCreateAction`: indique si l'action de création est autorisée
* ##### `showEditAction`: indique si l'action d'édition est autorisée
* ##### `disableAllActions`: indique si toutes les actions sont désactivées
* ##### `canSelect`: indique si la sélection d'une ligne est autorisée 
* ##### `selectedRow`: indique la ligne à sélectionner


#### Zoom sur `options`: 
L'objet `options` permet de configurer le tableau selon les données que l'on veut afficher.
* ##### `dataSource`: indique les données à afficher (array)
* ##### `defaultEntity`: indique les données par défaut utilisées lors de la création d'une entité. <br> Par exemple, avec `defaultEntity: {prenom: 'Fantomas'}` lorsque l'on va créer une nouvelle entité dans le tableau, la valeur par défaut pour `prenom` sera `Fantomas`.
* ##### `entityTypes`: indique le type de l'entité et sa configuration pour chacune de ses propriétés (cf plus bas pour plus de détails)
* ##### `idPropertyName`: indique le nom de la propriété qui correspondant à l'identifiant de l'entité; <br> Ce paramètre est **obligatoire** pour pouvoir sélectionner la bonne entité dans le tableau
* ##### `entitySelectBoxOptions`: indique les options de chaque `SelectBox` associée à une propriété de l'entité. <br> Par exemple, avec `dataSource: [{prenom: 'Marc', genre: 'Homme'}, {prenom: 'Sophie', genre: 'Femme']` on peut indiquer que le genre peut avoir seulement 2 valeurs possibles en rajoutant : `entitySelectBoxOptions: [{name: 'genre', values: [{id: 'Homme', label: 'Homme'}, {id: 'Femme', label: 'Femme'}]}]` (et avoir indiqué dans `entityTypes` que la propriété `genre` est de type `SELECTBOX`)
* ##### `entityPlaceHolders`: indique chaque `placeholders` (associé à une propriété de l'entité) à afficher lors de la création d'une entité. <br> Par exemple, avec `entityPlaceHolders: [{name: 'prenom', value: 'Ex: Romane'}]`
* ##### `sortName`: indique le nom de la **colonne** à trier par défaut
* ##### `sortDirection`: indique le sens du trie par défaut
* ##### `navigationUrlFt`: indique un lien de navigation. Il faut définir un callback retournant une URL.
* ##### `readOnlyFt`: indique si une entité est en lecture seule (son édition est désactivée). Note : la suppression et la navigation reste possible.
* ##### `readOnlyPropertyFt`: indique si la colonne (correspondante à la propriété en paramètre) de l'entité est en lecture seule (le champ est désactivé)

#### Zoom sur `entityTypes`: 
L'objet `entityTypes` permet de configurer divers comportement pour chaque propriété de l'entité.
* ##### `name`: indique le nom de la colonne
* ##### `type`: indique le type de la colonne (nombre, monnaie, booléen, ...)
* ##### `code`: indique le nom de la propriété
* ##### `sortEnabled`: indique si le trie est possible sur la colonne
* ##### `disableEditing`: indique si le champ est désactivé lors d'une édition ou d'une création
* ##### `tooltipHeader`: indique le message à afficher lorsqu'on survole le header de la colonne
* ##### `isMandatory`: indique si le champ est obligatoire (affiche une étoile rouge)

### Sorties
* ##### `changePwdEvent`: émet un événement avec l'entité ciblé en paramètre et une callback pour gérer les erreurs, lors du changement du mot de passe
* ##### `editEvent`: émet un événement avec l'entité ciblé en paramètre et une callback pour gérer les erreurs, lors de l'édition
* ##### `createEvent`: émet un événement avec l'entité ciblé en paramètre et une callback pour gérer les erreurs, lors de la création
* ##### `deleteEvent`: émet un événement avec l'entité ciblé en paramètre et une callback pour gérer les erreurs, lors de la suppression
* ##### `selectEvent`: émet un événement avec l'entité ciblé en paramètre lors de la sélection
* ##### `sortEvent`: émet un événement lorsqu'on veut trier une colonne
* ##### `startAction`: émet un événement lorsqu'on commence à créer ou éditer une entité
* ##### `endAction`:  émet un événement lorsqu'on termine la création ou l'édition d'une entité

### Services
* ##### `GenericTableService`: regroupe des fonctions utiles au tableau générique
* ##### `GenericTableErrorService`: regroupe les fonctions pour gérer les erreurs spécifiées dans la callback de retour (editEvent / createEvent / deleteEvent)
* ##### `GenericTableTypeService`: regroupe les fonctions pour identifier le type de la propriété (texte, nombre, monnaie, ...)

### Initialisation
Lors de l'initialisation du tableau (la première fois ou lorsque la configuration change), une **copie** des données sources est effectuées. <br> Cette **copie** permet de casser la référence entre les données du composant parent et les données du tableau. Ainsi, lorsqu'on modifie sans valider une entité, les données du composant parent ne seront pas affectées. <br>
Ensuite, on crée l'objet (`genericTableEntities`) qui va gérer le tableau générique grâce aux données fournies. <br>
Et une **copie** de cet objet (`genericTableEntitiesCopy`) est effectuée afin de gérer les cas d'annulation lors d'une édition ou d'une création (il faut retrouver l'ancienne valeur).

### Numeric directive
La directive `numeric` permet de saisir uniquement des chiffres.
#### Entrées
* ##### `decimals`: indique le nombre de décimal autorisé
* ##### `year`: indique s'il faut accepter seulement les années
* ##### `negative`: indique s'il faut accepter les nombres negatifs

**Notes:**
* ##### Si le champ de saisie accepte les nombres négatifs (`negative="true"`) alors il faut que le champ retourne un `string`. <br> Le signe `-` n'est pas un nombre ainsi on aura une erreur dans le champ: `NaN`, si le champ retourne un `number`.
* ##### Par manque de temps, l'option `year` est uniquement implémentée pour la page `Rapports`. 
