https://www.eewee.fr/postman-cest-quoi/

Comme indiqué précédemment le but de l'application est d’aider et sensibiliser les consommateurs à se préserver des situations litigieuses et à prendre leurs précautions pour éviter les abus de certains professionnels. Enfin, apprendre à déceler les offres trompeuses sur internet.

De cette manière, j’ai donc du créer une base de données afin que l’application soit dynamique afin de pouvoir la gérer, interagir avec cette base.. L’accès de cette application ne sera possible, que si l’utilisateur est membre. Pour cela, j’ai donc créé une page qui n’est ni plus ni moins que la page d’authentification. 
![Capture2PNG](https://user-images.githubusercontent.com/94375151/159541311-8e3eaefb-a602-41a7-86ca-effec54c7f6b.PNG)


**Expliquer la démarche effectuée **

On va utiliser une base de données MySQL qui est un langage pour transmettre des instructions à la base de données afin de stocker toutes les données du site : les news (avec la date de publication, le titre, le contenu, éventuellement l'auteur,…). Tout ceci va constituer notre base de données pour le site. Mais il ne suffit pas que la base de données existe. Il faut aussi pouvoir la gérer, interagir avec cette base. Il faut pouvoir envoyer des message à MySQL (messages qu'on appellera "requêtes"), afin de pouvoir ajouter des news, modifier des publications, supprimer, et tout simplement afficher des éléments de la base.


J'ai choisi d’utiliser une base de données MySQL pour stocker toutes les données du site : les news (avec la date de publication, le titre, le contenu, éventuellement l'auteur,…)  car c’est une base de données relationnelle qui correspond aux attentes et aux spécificités de notre projet, de par la structure de nos données consistante et normalisée.

SQL (sigle de Structured Query Language, en français => langage de requête structurée) est un langage normalisé servant à exploiter des bases de données relationnelles.

Pour cela, j’ai donc interrogé la base de données dans laquelle, j’avais au préalable saisi un ou deux utilisateurs afin que l’application puisse tourner. Pour vérifier cet accès, j’ai donc bien entendu utilisé des requêtes MySQL notamment pour interroger la base de données et plus exactement la table px_utilisateur qui permet de lister les membres de l’entreprise. La requête suivante permet de récupérer les informations de la base
de données. 