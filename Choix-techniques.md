# LocalStorage
- **token** : stocke le *Token* de connexion fourni par le serveur.
- **refreshToken** : stocke le *Refresh Token* permettant d'obtenir un nouveau *Token*.
- **user** : stocke les informations sur l'utilisateur courant.

# Services
- **NavigationService** : facilite les changements de page, notamment vers la page de connexion (`.goToLogin()`).
- **AuthService** : gère l'authentification de l'utilisateur, ainsi que son *Token* de connexion : `.login()`, `.logout()`, `.isAuthenticated()`, `.userAuth`, `.accessToken`. Note : il est possible de se brancher sur un Observable pour suivre les sessions (créations, fermetures) : `.userObservable`.
- **IsAdministratorGuardService** : permet de vérifier si l'utilisateur est authentifié en tant qu'administrateur : `.isAdministrator()`. Sert également de *guard* sur les navigations.
- **EnsureAuthenticatedService** : *guard* sur les navigations pour vérifier que l'utilisateur est authentifié.
- **AuthenticationHttpInterceptorService** : Injecte le *Token* dans les requêtes et gère les erreurs 401 (erreur d'authentification) sur le serveur. Important : pour les end-points `/api/auth/*` cette injection est désactivée. Note : l'injection pourrait théoriquement être gérée par la librairie *angular-jwt* ; en l'état ce n'est pas le cas.
- **PopupService** : permet d'afficher un message (une information ou une erreur) ponctuel (ou persistent jusqu'à un click) de type _snackbar_.
- **SpinnerService** : permet d'afficher un spinner d'attente. Méthodes : `.show()`, `.hide()`.

# Service de requêtes
Les développeurs pourront utiliser une instance de la classe `CrudService<T>` pour faciliter leur gestion du CRUD avec le serveur. Le service `ProjetsService` présente un exemple d'utilisation.

# Serveur d'API REST local
A été retiré de la solution ! Il faut désormais utiliser un serveur local.

~~En mode développement, la librairie [Json-Server](https://github.com/typicode/json-server) permet, le cas échéant, de simuler le serveur Flask et donc de s'en passer. Cette librairie lance un serveur (node) d'API REST en local. Il se base sur un fichier json pour exposer des endpoints et partager des données. De plus, un système de middleware (fichier JS) permet également de réagir dynamiquement aux requêtes. Cela est d'ailleurs exploité pour fournir un Token JWT valide ; grâce à la librairie [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken).~~

~~Pour exploiter cette librairie, un sous-répertoire 'api' a été ajouté à la solution. Il contient un middleware ('middlewareJsonServer.js'), la configuration des endpoints ('db.json') et un fichier définissant la route principale ('routes.json'). Les développeurs pourront définir les endpoints et les données à retourner dans 'db.json', voir modifier 'middlewareJsonServer.js' si une interception HTTP est nécessaire, pour un besoin spécifique. Pour lancer le serveur, il suffit de lancer la commande `npm run api` dans un terminal, sur le dossier de la solution. Par défaut, le port utilisé est le 5000 ; cela est modifiable dans 'package.json -> script -> api -> port'.~~

~~Important : par défaut, la librairie ne supporte pas des noms d'identifiant différents de "id". Cela m'a contraint a ajouter un traitement dans le middleware et à définir 2 identifiants dans le json, ex : `"projets": [
    {
      "id": 1,
      "id_p": 1, ...`. Cela est pratiquement transparent pour les développeurs.~~

~~Pour davantage d'information, reportez-vous sur la page GitHub de la librairie.~~

## Composants partagés
- La **table générique** (`GenericTableComponent`) : facilite la gestion des affichages en table. Cf. [le détail](./Tableau-générique).
- La **boîte de confirmation/dialogue** (`GenericDialogComponent`) : uniformise une demande de validation.