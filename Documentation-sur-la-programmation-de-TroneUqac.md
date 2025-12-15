

# Serveur Flask

Le serveur flask utilise la libraire python [Flask](https://flask.palletsprojects.com/en/stable/)  pour faire le lien entre les différentes pages et s'occuper de la gestions des toilettes. Il permet de rediriger vers la page de connexion si l'utilisateur n'est pas connectée, de mettre à jours les toilettes lors de la notation et de passer en paramètre une toilette vers la page de notation.

# Tri des toilettes

# Notation des toilettes

# Stockage des toilettes

Les différentes toilettes de l'UQAC sont stockés dans un fichier JSON qui est chargé par l'application python lorsque nécessaire.

## Page de connexion
La page de connexion utilise principalement le serveur flask pour fonctionner. Les utilisateurs sont stockés dans un JSON **(très mauvaise pratique, à changer)**. L'application python permet de faire des liens avec divers fonction pour charger un compte ou en créer un.