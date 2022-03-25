Sensibilisation
Un mot de passe doit avoir un niveau minimum de complexité pour ne pas être facilement deviné à des fins malveillantes. Pour se faire, on avertit généralement l'utilisateur si la complexité n'est pas suffisante selon les bonnes pratiques Opquast. Dans Stop Arnaques ce procédé est géré dans la partie front de l'application, pour l'utilisation d'une input via notre composant 'FormInput' avec le nom 'password' utilisé pour le mot de passe utilisateur et celui d'un  voyage, en passant la dans les prop 'register={register(rulesPassword)}' pour y passer les règles décrites dans le screen ci-joint. En définissant dans les règles on vérifie via un pattern Regex que le mot de passe entré dispose bien de au moins :
• une lettre majuscule
• une lettre minuscule
• un chiffre
• un caractère spécial (#?!@$%^&*-/)
• 8 caractères
Si la condition n'est pas validée, alors une erreur sera affichée sous le champ concerné à la soumission du formulaire.

Validation 

En plus de la sensibilisation, on place sous le champ 'password' une input au nom 'passwordConfirm' qui est aussi de type password. Ce champ obligatoire dispose ici dans ses règles d'une validation de la valeur à celle présente dans le champ 'password'. Si la valeur de ce champ n'est pas remplie et n'est pas égale à 'password' alors une erreur sera affichée et le formulaire ne sera pas soumis.