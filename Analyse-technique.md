# Architecture 

*Schéma représentant l'architecture de l'application Web*
![Schéma architecture](
![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/71372147/160301296-fac2427a-3696-4d1d-9813-07bb3d8ecdfa.png)



- L'utilisateur utilise le site Web
- Le site demande à l'API les données que l'utilisateur souhaite
- L'API questionne la Base de donnée
- La base de donnée renvoie une réponse à l'API
- L'API donnes au site web les infos qu'il à demandé

# Backend

**Symfony**
Nous avons choisit d'utiliser php/symfony et Mongodb.

1. Justification du choix 

La plupart des sites sont conçus avec PHP. Symfony est un Framework open source basé sur PHP qui simplifie et accélère le processus de création des projets, simples ou complexes. Le framework est utilisé dans un large nombre d'entreprises et est maintenu aux standards attendus avec des updates régulières.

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
├── .idea
├── assets
   └── components
   └── controllers
   └── pages
   └── styles
   └── app.js
   └── bootstrap.js
   └── controller.json
├── bin
├── config
├── node_modules
├── public
├── src
│   └── Controller
├──templates
   └── default
      └── admin.html.twig
      └── index.html.twig
   └── base.html.twig

│
├── var
├── vendor
│
└── ...
```

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

Pour ce projet on a choisi de faire un API interne qui respecte la convention REST pour avoir une separation entre l'interface et le backend. Cela permet de la flexibilité. Entre requests aucun client va pouvoir interagir avec le serveur. L'API sera crée en utilisant Symfony et on va travailler dessus en utilisant PHP.


|   Documentation   |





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