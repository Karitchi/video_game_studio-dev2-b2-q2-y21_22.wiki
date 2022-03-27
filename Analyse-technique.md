# Architecture 

*Schéma représentant l'architecture de l'application Web*
![Schéma architecture](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio.png#R5ZnbcpswEIafhst2MOLgXPqQppmm00w9bdredGRQsBqBXCFiu09fyQgMEvGp2OkkM75Ai1jE%2F%2B2KXWyBUbK8YnA%2B%2B0gjRCzHjpYWGFuO03Mdx5I%2FO1oVlsBzC0PMcKQmbQwT%2FAcpo62sOY5Q1pjIKSUcz5vGkKYpCnnDBhmji%2Ba0e0qad53DGBmGSQiJab3DEZ8V1r4TbOzvEY5n5Z17%2FkVxJoHlZPUk2QxGdFEzgUsLjBilvDhKliNEpHilLsV17544Wy2MoZTvc0HgIG9Or3568OuHdOGQ4Y8v%2BI2i8whJrh5YLZavSgVQGg2kkGIUEphlOLTAcMYTIgw9cchonkZI3sQWo%2BJyFBmqbpZZYoQsRnzL2kAlkoguRBPE2Upct9hg8JS0sxqB0sYQgRw%2FNpcBVTTElbvqDrcUiwU6dhm5QPlRceu6dtNFRnMWInVVXXbd0cUOR4UOhiOhOVzVps3lhKw%2BQxzUhNmY1twPiAFgxMAEcyQsd2hqREO2wAmBKapQPyLG0XI7bBOiuqBKcyUOKMWqQe71Wij3bE3FOtGGQIeq4bZkhE%2FEbYdCDD%2BWB9cpRywVsatOiPtU58z0IUTsVVIvsQHM0TqLaC5WMFzMhMyTOQylcSG2z2ZedSCva%2B8hr9Mib%2F9U6nq71R3cXu8lLGcYprEcnUFJT89i21TSP6eQ%2Fm4hx5DDIRSht4%2BaVXCuCBbbOQO7ZZ0WG%2F%2FNtDLA8CFevw4%2B5Vy4QcqeFW%2F1ntcNi8DZHdUdsaDTX7KocGwCp4g8ofOXDLGnNd5Ksf6ginoLkzwhg5BTJnxK4bCoTm7kem5phjmmqZgypZzTpDZhQHAsT3CqUaMFmlFVL9ndUNkjQUALFP9wKGKouByQLxct%2BfK%2FFDpuu7DnKXSAXuiAIwsd0NfSMtiv0OmqjCnLhPMjfi50rlY9uXoy7Y0OuNsdnRpd522IAMRW3%2BqD73Lw1vHK8XhZPztedZ%2FW3nPGhqe9JF3nyNjwAi2tzx0bZnvywtPaqDW9Y9Hp%2B4Pu6NTo2nqpF43OdzvKOr3GNRydGl1bo%2Fai0RmKH5t1vl5QnTvrzNbwM%2Fqdo4wbBEW1z5vMoGobQiS%2FcbT0EwmOonXPzZBo6%2BB07UryVd%2BnhF9vaHlj6SvntGz9ZBfIGX0QfQeRjcw4petvSPeYEM1k%2FXsvYtS05Ua4o0PUk6yzbr0XvHom%2BlutaheejUm%2FhUk2p6n8YvJKoABXK%2FwDE0pwTijlI7xmKF7fa0Jp%2Bb7VERQx3PwBVbyANn%2Fjgcu%2F)

- L'utilisateur utilise le site Web
- Le site demande à l'API les données que l'utilisateur souhaite
- L'API questionne la Base de donnée
- La base de donnée renvoie une réponse à l'API
- L'API donnes au site web les infos qu'il à demandé

# Backend

**Symfony**
Nous avons choisit d'utiliser php/symfony et Mongodb.

1. Justification du choix 

Symfony est un framework open-source basé sur PHP qui utilise le modèle de conception de projet MVC. Il permet aux développeurs de créer des applications évolutives et d'expérimenter l'environnement RAD (Rapid Application Development). Le cadre permet de tester, de déboguer et de documenter facilement des applications robustes de niveau entreprise.

### Avantages
- Capacités de gain de temps
- flexibilité
- Facilité d'utilisation

### Désavantage
- Difficile à maîtriser

### Concurent écarté

**Laravel** est un framework Web open source connu pour sa gestion côté serveur du routage, de l'authentification HTML, des modèles, etc. Laravel est écrit en PHP et est basé sur Symfony qui fournit des composants/bibliothèques PHP réutilisables.

**Ruby on Rails** - Un framework d'application Web qui comprend tout le nécessaire pour créer des applications Web basées sur une base de données selon le modèle Model-View-Controller (MVC).

2. Organisation du code

```
Web-App
├── models
├── src
│   └── Controller
│
├── templates
│
└── ...
```

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

Pour ce projet on a choisi de faire un API interne pour avoir une separation entre l'interface et le backend. Cela permet de la flexibilité. Entre requests aucun client va pouvoir interagir avec le serveur. L'API sera crée en utilisant Symfony et on va travailler dessus en utilisant PHP.


|   Documentation   |
|   https://symfony.com/doc/current/index.html   |
|   https://symfony.com/projects/apiplatform   |





# Base de données : Mongodb

1. Justification du choix 

Dans notre projet, le client veut pouvoir modifier des donnes facilement. Le client doit aussi créer des nouvelles pages ou annonces facilement. Notre app doit pouvoir accommoder une large quantité des données.

Grace a leur scalabilité, performances et flexibilité, on avait choisis de travailler avec une basse de donnée non-relationnelle.

### Avantages
- Fonctionnalités rapide à déployés par rapport à mysql, etc...
- Mongodb propose un support pertinent et leurs équipes répondent vite.
- La performance.
- La sécurité.

### Désavantage
- Certaines fonctionnalités disponible dans mysql ou autre ne sont pas encore implémentées.
- Pas de système direct pour créer des liens entre les documents.

2. Diagrammes
![Untitled Workspace (2)](https://user-images.githubusercontent.com/60783220/159186075-06830b4e-fb04-4a17-9589-d3ebd2121c48.png)

Les données sont classées par objets, contenant a chaque fois un id pour les identifier et différents champs pour le contenu. 

# Frontend 

## React

1. Justification du choix du framework JS  

Le framework utilisé serra React. 
React est un framework relativement récent (2013) mais est déjà l'un des plus utilisé. Il vient de base avec une petite base de fonction intégrée mais on peut facilement ajouté des librairies en cas de besoin pour augmenté ces dernières. React se base sur le principe de composants, qui sont des petits modules que nous paramétrons comme nous le souhaitons (HTML, JS et CSS) et puis venons insérer dans notre page. Grâce à ce système, nous pouvons facilement réutilisé ces éléments, avons un code plus claire et ordonné et avons à notre disposition pleins d'éléments créé par la communauté qui nous permet de gagné en temps et en efficacité.  

### Avantages
 
- flexible
- varié
- bien documenté 
- relativement facile à prendre en main
- rapide
- permet de charger les data sans rafraîchir la page

### Désavantage

- nécessite de comprendre le modèle MVC
- peu de documentation officiel

### Concurent écarté

**Angular** est en étroite concurrence avec React est un excellent framework avec beaucoup de fonctionnalités. Il à été écarté car nous l'avons jugé comme trop complexe à prendre en main, se qui retarderait le développement.  

**Vue.js** est l'étoile montante du framwork. Il est connue pour être facile d'utilisation et performant. Il à été écarté car il est le framework ayant le moins de fonctionnalités parmi ceux cité au-dessus.

2. Justification du choix pour la mise en oeuvre du CSS  

Bootstrap-React: une bibliothèque permettant de profité des avantages bootstrap (permet de faire du responsive) tous en faisant du react.

3. Organisation du code

*Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend*

```
Web-App
├── assets
│   ├── assets
│   ├── components
│   ├── controllers
│   ├── styles
│   └── app.js
│
├── templates
│
└── ...
```
```![Organisation du code](https://user-images.githubusercontent.com/62069633/159045555-0a3e9c86-8654-4cbd-b22f-7366e5dc8bc5.png)```

4. Apparence

Lien vers maquettes - https://www.figma.com/file/ZojA8tDn9e7yk8raLzMboz/Untitled?node-id=34%3A187

![Untitled](https://user-images.githubusercontent.com/60783220/159186508-802df79b-cb9f-45cf-a82d-e6700e6f4068.png)


5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]