# Architecture 

[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

# Backend

**[Technologie choisie]**
Nous avons choisit d'utiliser php/symfony et mysql.

1. Justification du choix 

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres.  Le choix effectué ne doit pas être trivial.  

Exemples de ce qu'il ne faut pas faire : 
"Nous avons choisi Django" 
- "parce que nous avons fait du Python en Q1 "
- "parce que nous avions envie d'apprendre cette technologique "
- "parce que c'est une technologie très utilisée sur Internet ]

php/symfony est la manière la plus simple d’implémenter notre site. Cette technologie nous permet de ne pas avoir a gérer le coté asynchrone de node js dont nous n'avons de toute façon pas besoin.

2. Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : mysql

1. Justification du choix 

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

**React**

1. Justification du choix du framework JS  
Le framework utilisé serra React. 
React est un framework relativement récent (2013) mais est déjà l'un des plus utilisé. Il vient de base avec une petite base de fonction intégréer mais on peut facilement ajouté des librairies en cas de besoin pour augmenté ces dernières. React se base sur le principe de composants, qui sont des petits modules que nous paramettrons comme nous le souhaittons (HTML, JS et CSS) et puis venons insérer dans notre page. Grâce à ce système, nous pouvons facilement réutilisé ces éléments, avons un code plus claire et ordonné et avons à notre dispossisions pleins d'éléments précréer par la communauté qui nous permets de gagné en temps et en éfficasiter.  

*Avantages*
 
- flexible
- varié
- bien documenté 
- relativement facile à prendre en main
- rapide
- permet de charger les data sans rafraichir la page.

2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]