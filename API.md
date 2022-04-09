
Les services REST représentent un style d'architecture pour développer des services web. Une API qui respecte les principes REST est appelée API-RESTful.
Les principes clés de REST impliquent la séparation de l'API en ressources logiques. Ce qui revient à penser à comment obtenir chaque ressource.

Une ressource est un objet ou une représentation d'objets contenant éventuellement des données. Exemple : un employé d'une société est une ressource. Une fois que la ressource est identifiée, on a besoin de la manipuler. Par exemple la mettre à jour, supprimer, ou en créer une autre.
La manipulation de ces ressources repose sur le protocole HTTP à travers les méthodes d'actions GET, POST, PUT, PATCH, DELETE.

HTTP définit un ensemble de méthodes de requête qui indiquent l'action que l'on souhaite réaliser sur la ressource indiquée. Bien qu'on rencontre également des noms (en anglais), ces méthodes sont souvent appelées verbes HTTP. 


https://www.eewee.fr/postman-cest-quoi/


# BACK END PARTIE API : 

Comme indiqué précédemment le but de l'application est d’aider et sensibiliser les consommateurs à se préserver des situations litigieuses et à prendre leurs précautions pour éviter les abus de certains professionnels. Enfin, apprendre à déceler les offres trompeuses sur internet.
De cette manière, j’ai donc du créer une base de données pour que l’application soit dynamique afin de pouvoir la gérer, interagir avec cette base.. 
J'ai créée une API permettant de récupérer les articles de l'application. J'ai donc besoin d'une class article et pour répondre a mes besoins spécifiques j'ai besoin des titres de l'article, d'une accroche et du  contenu. 

Le but étant d'exposer des services au front afin que le front puisse nous appeler pour récupérer des articles etc. Avec spring je pourrais appeler une méthode Java de l'extérieur grâce au @mapping qui permet de faire la liaison entre le code java qui peut être exécuter et le monde extérieur. 
Pour faire un appel depuis notre front l'API, l'URL du fetch est fondamentale. Grâce a l'URL, un chemin sera spécifié permettant d'exécuter le bout de code JAVA correspondant, il s'agit donc d'une opération de mapping entre la méthode HTPP et le code java. 


J'ai crée une class controlleur. Il vient du Framework spring. Très important car l'API sera découpé pour responsabilisé les différentes couches de notre api. Un contrôleur permet d'exposer des services au monde extérieur et c'est notre point d'entrée du back-end. Cela permet aux client d'API de nous appeler c'est donc une ouverture vers l'API. C'est donc cela la responsabilité d'un contrôleur. Ca fait partie des dépendances de spring. On vient dire a spring que cette classe est un contrôleur et grâce à  ca il va faire des traitements et parmi ces traitements il trouvera des méthodes de mapping. Nous sommes dans le point d'entrée d'une API. Le contrôleur est la première partie de l'API dont le rôle est d'exposer les services au monde extérieure. exemple : un internaute récupère le front dans une application qui va être récupérer dans le navigateur et exécuter par le navigateur et ensuite il y'a des API pour chercher des données donc les API sont accessibles au grand public (exception intranet ou il faut un compte).


J'ai utilisé le client web Postman afin de tester mon application (API  : chargé du traitement des données propres à un secteur d'activité on parle de logique métier)


@get: pour annoter la méthode et non la class, il fait partie des méthodes de mapping pour chacun des verbes HTTP. Fait partie d'une des dépendances de spring. Pour atteindre la méthode, il faut spécifier le chemin exacte pour que la méthode soit exécuter (entre les parenthèses on spécifie une chaine de caractère qui va être le chemin a appeler pour atteindre le service). 

le format JSON : format d'échange privilégié dans le monde est le JSON, cad toutes les données vont retourné un JSON. En java michel jackson c'est cette librairie ou spring s'appuie pour convertir les objets java en une chaine de caractère au format JSON. C'est donc fait automatiquement. 

Pour mon application on écrit des classes qui vont représenter les données de l'application, des articles, des vidéos, des photos etc.. 

Création de compte  submit dans le front, angular va transformer login et mdp en un json et va envoyé ce json a l'api et le travail de l'API est de convertir ce json en un objet java car on va plus manipuler le json directement mais sa représentation en une instance objet java de la classe. 




![Capture2PNG](https://user-images.githubusercontent.com/94375151/159541311-8e3eaefb-a602-41a7-86ca-effec54c7f6b.PNG)


**Expliquer la démarche effectuée **


J'ai utilisé la base de donnée relationnel qui permet de stocker et donne accès à des points de données qui sont reliés les uns aux autres avec le langage de requête structuré (SQL) pour écrire et interroger des données dans une base de données. 


Dans le cadre de la formation, nous avions utilisé un type de base de données SQL PostgreSQL qui met davantage l’accent sur le respect de la syntaxe SQL standard que d’autres bases de données  car si certaines sont gratuites open-source et sans licences (dont celle-ci) d’autres sont propriétaires. J’ai donc bien entendu utilisé des requêtes PostgreSQL (messages qu'on appellera "requêtes"), afin de pouvoir ajouter des news, modifier des publications, supprimer, et tout simplement afficher des éléments de la base dans mon application. 
L' API doit pouvoir se connecter à postgreSQL pour cela j'ai indiqué les informations du sgbdr (mot de passe et login). 



![kisspng-postgresql-database-computer-software-installation-back-5ac4da202c8f64 4810271315228503361825](https://user-images.githubusercontent.com/94375151/160291710-ada3fc5a-48e6-4059-9a8b-4f9b94bd4d1e.jpg)

