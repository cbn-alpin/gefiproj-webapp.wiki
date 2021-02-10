## Motivations
L'application développé utilise de nombreux tableaux pour présenter/manipuler diverses données. Nous avons fais le choix d'utiliser un composant générique afin de gérer ces différents tableaux. Cela implique, une phase de configuration pour assurer le bon fonctionnement des différents tableaux issue du tableau générique.

## Comment ça fonctionne ?
Un système d'entrées / sorties est mis en place afin que toutes les modifications du tableaux soient géré par le composant parent (celui qui appel le tableau générique)

### Inputs
#### `title`: indique le nom du tableau
#### `options`: indique les options du tableau
#### `isReadOnly`: indique que la seule action possible est la navigation (si la fonction `navigationUrlFt` est défini par le parent dans `options`)
#### `showActions`: indique si oui ou non on affiche la colonne actions dans le tableau
#### ``:
#### ``:
#### ``:
#### ``:
  @Input() showDeleteAction = true;

  @Input() canSelect = false;

  @Input() autoSelectFirstRow = false;

  @Input() selectedRow: T;

  @Input() showChangePwdAction = false;

  @Input() showCreateAction: boolean = true;

  @Input() showEditAction: boolean = true;
Pour configurer un tableau, il faut créer un objet `options` et le passer en paramètre du tableau générique`  <app-generic-table
    [title]="title"
    [(options)]="options"
    [showActions]="isAdministrator"
    (editEvent)="onEdit($event)"
    (createEvent)="onCreate($event)"
    (deleteEvent)="onDelete($event)"
    (sortEvent)="onSortChanged($event)"
  >
  </app-generic-table>`
### Configuration (options)
### Actions (retourne un événement)
### Services (erreurs / types)
## Évolutions
# WIP
