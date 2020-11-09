# LocalStorage
- token : stocke le *Token* de connexion fourni par le serveur.

# Services
- **NavigationService** : facilite les changements de page, notamment vers la page de connexion (`.goToLogin()`).
- **AuthService** : gère l'authentification de l'utilisateur, ainsi que son *Token* de connexion : `.login()`, `.logout()`, `.isAuthenticated()`, `.userAuth`, `.accessToken`. Note : il est possible de se brancher sur un Observable pour suivre les session (créations, fermetures) : `.userObservable`.
- **IsAdministratorGuardService** : permet de vérifier si l'utilisateur est authentifié en tant qu'administrateur : `.isAdministrator()`. Sert également de *guard* sur les navigations.
- **EnsureAuthenticatedService** : *guard* sur les navigations pour vérifier que l'utilisateur est authentifié.
- **AuthenticationHttpInterceptorService** : Injecte le *Token* dans les requêtes et gère les erreurs 401 (erreur d'authentification) sur le serveur. Note : l'injection est actuellement désactivée au profit de la librairie *angular-jwt*.