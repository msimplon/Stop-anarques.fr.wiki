Pour concevoir mon application, j'ai utilisé Spring Boot du framework Spring qui est un sous projet de Spring qui vise à rendre Spring plus facile d'utilisation en éliminant plusieurs étapes de configuration. L'objectif de Spring Boot est de permettre aux développeurs de se concentrer sur des tâches techniques et non des tâches de configurations,


La première étape implique de générer la base de votre projet. J'ai donc crée un nouveau projet dans l'IDE Eclipse et j'ai ajouté les dépendances nécessaires 
![image](https://user-images.githubusercontent.com/94375151/161389844-6c9e4e55-5758-4e58-ba1c-8aded75fb456.png)

Pour mettre en place le service d'extraction, il nous faut un objet utilisateur (User). Nous aimerions aussi connaître les rôles de chaque utilisateur, par exemple s'il est administrateur (ROLE_ADMIN) ou simple utilisateur (ROLE_USER) de l'application. Il faudra donc aussi créer un objet Role pour stocker ces informations.

Par la suite, j'ai insérer mes notations @controler et les @mapping dans ma classe dans un package nommé "controller". La classe "controller" est un contrôleur utilitaire qui va nous renseigner automatiquement dès le démarrage du client si le serveur est actif. 

Le @maping permet de faire la liaison entre le code java qui peut être exécuter et le monde extérieur. Autrement dit, j'ai effectué une opération de mapping entre la méthode HTPP et le code JAVA.

Le @restControler quant à lui permet d'exposer au monde extérieur des services et c'est le point d'entrée de notre back-end.  

![CaptureSpringboot](https://user-images.githubusercontent.com/94375151/161726765-9da86d72-d069-4279-93b1-13cc10c7772e.PNG)


L'annotation @CrossOrigin(origins = "http://localhost:8080", maxAge = 3600) permet de favoriser une communication distante entre le client et le serveur, c'est-à-dire lorsque le client et le serveur sont déployés dans deux serveurs distincts, ce qui permet d'éviter des problèmes réseaux. Compiler et déployer l'application dans Tomcat. Vous pouvez utiliser n'importe quel client REST pour faire les tests. Pour le cas présent, j'utilise Postman. Voici la procédure pour teser:

l'annotation @GetMapping permet de traiter les requêtes HTTP GET.

Test d'extraction des utilisateurs
Ouvrez votre client Rest préféré.
Choisir la méthode GET.
Entrez l'URL qui pointe vers la resource: http://localhost:8080/springboot-restserver/user/users.
paramétrez le header pour indiquer le type de contenu, dans le cas présent, on aura Content-Type = application/json.
Exécutez la requête.
Voici le paramétrage en image:

mettre image postman

