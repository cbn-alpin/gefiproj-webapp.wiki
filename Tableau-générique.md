## Motivations
L'application développé utilise de nombreux tableaux pour présenter/manipuler diverses données. Nous avons fais le choix d'utiliser un composant générique afin de gérer ces différents tableaux. Cela implique, une phase de configuration pour assurer le bon fonctionnement des différents tableaux issue du tableau générique.

## Comment ça fonctionne ?
Un système d'entrées / sorties est mis en place afin que toutes les modifications du tableaux soient géré par le composant parent (celui qui appel le tableau générique). <br>
Le tableau permet les actions suivantes: création, modification, suppression, sélection, navigation, trie. <br>
Pour chaque actions déclenché un événement est déclenchée qui se traduit pas une sortie (Output) du tableau générique vers son composant parent. <br>
Lorsque l'objet `options` est modifié par le composant parent, le tableau se recharge automatiquement. <br>
Le tableau gère les `inputs` suivants: nombre, texte, date, monnaie positive(euro), monnaie positive et négative, booléen, select box et text area.

### Entrées
* ##### `title`: indique le nom du tableau
* ##### `options`: indique les options du tableau
* ##### `isReadOnly`: indique que la seule action possible est la navigation (si la fonction `navigationUrlFt` est défini par le parent dans `options`)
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
* ##### `entityTypes`: indique le type de l'entité et sa configuration chacune de ses propriétés
* ##### `idPropertyName`: indique le nom de la propriété qui correspondant à l'id de l'entité; <br> Ce paramêtre est **obligatoire** pour pouvoir sélectionné la bonne entité dans le tableau
* ##### `entitySelectBoxOptions`: indique les options de chaque `SelectBox` associè à une propriété de l'entité. <br> Par exemple, avec `dataSource: [{prenom: 'Marc', genre: 'Homme'}, {prenom: 'Sophie', genre: 'Femme']` on peut indiquer que le genre peut avoir seulement 2 valeurs possibles en rajoutant: `entitySelectBoxOptions: [{name: 'genre', values: [{id: 'Homme', label: 'Homme'}, {id: 'Femme', label: 'Femme'}]}]` (et avoir indiqué dans `entityTypes` que la proriété `genre` est de type `SELECTBOX`
* ##### `entityPlaceHolders`: indique chaque `placeholders` (associè à une propriété de l'entité) à affiché lors de la création d'une entité. <br> Par exemple, avec `entityPlaceHolders: [{name: 'prenom', value: 'Ex: Romane'}]`
* ##### `sortName`: indique le nom de la **colonne** à trié par défaut
* ##### `sortDirection`: indique le sens du trie par défaut
* ##### `navigationUrlFt`: 
* ##### ``: 

  /**
   * Indique un lien de navigation. Il faut définir un callback retournant une URL.
   */
  ?: (item: T) => string;

  /**
   * Indique si l'item est en lecture seule.
   * Note : cela n'empêche pas la suppression.
   */
  readOnlyFt?: (item: T) => boolean;

  /**
   * Indique si la colonne (correspondante à la propriété en paramètre) de l'item est en lecture seule.
   */
  readOnlyPropertyFt?: (item: T, propertyName: string) => boolean;
### Sorties
### Configuration (options)
### Actions (retourne un événement)
### Services (erreurs / types)
## Évolutions
# WIP
