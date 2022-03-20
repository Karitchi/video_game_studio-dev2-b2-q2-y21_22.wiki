# Architecture 

*Schéma représentant l'architecture de l'application Web*
![Schéma architecture](https://user-images.githubusercontent.com/62069633/159042347-6890c136-7cd5-4497-9726-84d359f83cf9.png)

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
├── modules
│   └── ...
├── src
│   ├── Controller
│   │   └── DefaultController.php
├── templates
│   ├── default
│   │   └── index.html.twig
│   └── base.html.twig
└── ...
```

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : Mongodb

1. Justification du choix 

On a travaillé avec MongoDB dans le premier semestre et on a constaté que c'est un bon choix pour notre base de données grace a son scalabilité ses performances et sa flexibilité.
Il utilise aussi un système de gestion en JSON et BSON qui est toujours un plus pour nous.

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

## React

1. Justification du choix du framework JS  

Le framework utilisé serra React. 
React est un framework relativement récent (2013) mais est déjà l'un des plus utilisé. Il vient de base avec une petite base de fonction intégréer mais on peut facilement ajouté des librairies en cas de besoin pour augmenté ces dernières. React se base sur le principe de composants, qui sont des petits modules que nous paramettrons comme nous le souhaittons (HTML, JS et CSS) et puis venons insérer dans notre page. Grâce à ce système, nous pouvons facilement réutilisé ces éléments, avons un code plus claire et ordonné et avons à notre dispossisions pleins d'éléments précréer par la communauté qui nous permets de gagné en temps et en éfficasiter.  

### Avantages
 
- flexible
- varié
- bien documenté 
- relativement facile à prendre en main
- rapide
- permet de charger les data sans rafraichir la page

### Désavantage

- nécessite de comprendre le modèle MVC
- peu de documentation officiel

### Concurent écarté

**Angular** est très étoite concurence avec React est un excellent framework avec beaucoup de fonctionnalités. Il à été écarté car nous l'avons jugé comme trop complexe à prendre en main, se qui retarderait le dévloppement.  

**Vue.js** est l'étoile montante du framwork. Il est connue pour être facile d'utilisation et performant. Il à été écarté car il est le framwork ayant le moins de fonctionalités parmis ceux sité au-dessus.

2. Justification du choix pour la mise en oeuvre du CSS  

Bootstrap-React: une bibliothèque permetant de profité des avantages bootstrap (permet de faire du responsive) tous en faisant du react.

3. Organisation du code

*Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend*
![Organisation du code](https://user-images.githubusercontent.com/62069633/159045555-0a3e9c86-8654-4cbd-b22f-7366e5dc8bc5.png)

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]