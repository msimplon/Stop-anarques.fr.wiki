Le composant de connexion contient un formulaire avec la méthode FormBuilder pour soumettre le courriel et le mot de passe de l’utilisateur.
•	Le composant d’inscription quant à lui permettra à l’utilisateur de créer un compte 
Par la suite, j’ai ajouté ces composants au module de routage.
J’ai modifié mon app.component.html en supprimant le code HTML par défaut écrit dans ce fichier mais j’ai laissé <router-outlet></router-outlet>. Puis, j’ai importé le ReactiveFormsModule dans le module d’application et importer FormBuilder, FormGroup, Validators dans mon composant. Ts. 
Une fois les modules mis à jour, j’ai pu commencer le code de mon formulaire dans le html et le composant.ts.
