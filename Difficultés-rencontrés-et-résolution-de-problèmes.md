Maintenant que vous avez en tête les grandes lignes de l’analyse de mon projet, je vais désormais vous parler de l’application en elle-même, c’est-à-dire avec les problèmes que j’ai rencontrés et en vous expliquant la solution que j’ai adoptée pour pallier à ces derniers  : 


Lors de mon parcours de formation, ma principale difficulté étaient les problèmes basiques de syntaxe en Javascript. En sachant que JavaScript est sensible à la casse, et que la moindre différence dans l'orthographe ou la casse déclenchera une erreur. 

En effet, il est indispensable de s’assurer que le code fonctionne en général, avant de me concentrer sur les problèmes en navigateur-croisé.

J’ai fait face à des problèmes basiques de syntaxe et de logique. Pour pallier à cette difficulté, j’ai effectué des recherches dans la documentation officielle de « developer Mozilla.org » qui m’a guidé vers l’onglet résolution JavaScript.

Les erreurs de syntaxe sont les fautes d'orthographe. Elles empêchent réellement le programme de fonctionner ou l'arrêtent en cours de chemin — elles sont accompagnées de messages d’erreur. C'est une erreur très facile à trouver, et le navigateur fournit quelques indices pour en sortir. 
Par exemple, dans ma console : 

Lorsque nous devons utiliser des instructions conditionnelles pour traiter plusieurs conditions, si je risque de ne pas fournir les parenthèses si nécessaire, cela pourrait entrainer des failles de syntaxe.
Il y’a une croix rouge indiquant que c'est une erreur.
Ensuite un message d'erreur précisant ce qui ne va pas. 
Un lien "Learn More" ("En savoir plus") pointant sur une page MDN explicitant ce que l'erreur signifie avec pléthore de détails.

Le nom du fichier JavaScript, lié à l'onglet Debugger de l'outil de développement. Si vous suivez le lien, vous verrez exactement la ligne dans laquelle l'erreur est mise en évidence.

Le numéro de la ligne où se situe l'erreur, et le rang du caractère dans cette ligne où l'erreur a été repérée pour la première fois. 

Pour éviter de telles erreurs de syntaxe, je passais du temps à apprendre les règles grammaticales du langage de programmation JavaScript grâce à une pratique approfondie du codage ce qui me permet de facilement repérer les erreurs grammaticales et éviter de les expédier avec votre application développée.
 
Extrait d’une erreur syntaxte en javascript :

https://developer.mozilla.org/enUS/docs/Web/JavaScript/Reference/Errors/Missing_parenthesis_after_condition



