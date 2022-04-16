
Application.properties : spring va chercher ce fichier au démarrage, ca permet à l'api de se co à la bdd pour faire els opérations qu'on lui demande de faire dans l'api  (select, update, insert). C'est donc un fichier avec des propriétés. 
Notre API et notre base de données sont séparer c'est pas les mêmes applicatifs ni même programmes mais pour sauvegarder et récupérer des données quil fait que l'api soit en mesure d'établir une connexion avec la BDD. Donc typiquement le fichier de configuration le fichier va contenir 3 ligne avec l'adresse l'url pour situer ou se trouve la bdd et préciser le type.

Notre API et notre base de données sont séparer c'est pas les mêmes applicatifs ni même programmes mais pour sauvegarder et récupérer des données quil fait que l'api soit en mesure d'établir une connexion avec la BDD. Donc typiquement le fichier de configuration le fichier va contenir 3 ligne avec l'adresse l'url pour situer ou se trouve la bdd et préciser le type.


Démarche : j'ai crée une entité, un repository , la couche service avec l'interface et la class à écrire et son implémentation et le controller. Le service doit etre avant l'implémentation car l'implémentation référence le service. Ils sont exécuter dans cet ordre car dans le code même l'interface repository doit référencé l'entité. Dans le service je fait une référence au repository donc il faut que le repository puisse exister. 


