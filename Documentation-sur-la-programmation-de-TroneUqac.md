# Serveur Flask
Le serveur flask utilise la librairie python [Flask](https://flask.palletsprojects.com/en/stable/) 
pour faire le lien entre les différentes pages et s'occuper de la gestion des toilettes. 
Il permet de rediriger vers la page de connexion si l'utilisateur n'est pas connecté, 
de mettre à jour les toilettes lors de la notation et de passer en paramètre une toilette vers la page de notation.

# Page de connexion
La page de connexion utilise principalement le serveur flask pour fonctionner. 
Les utilisateurs sont stockés dans un JSON **(très mauvaise pratique, à changer)**. 
L'application python permet de faire des liens avec divers fonction pour charger un compte ou en créer un.

# Tri des toilettes
Le tri des toilettes permet à l'utilisateur de retrouver plus rapidement une toilette.
La page principale propose des filtres (ex : bâtiment/étage) et/ou un tri (ex : meilleure note, pire note).
Le filtrage est appliqué côté client à l'aide de JavaScript en réorganisant la liste affichée
selon les critères sélectionnés par l'utilisateur.

# Notation des toilettes
La notation des toilettes est basé sur quatre critères qui utilisent des fonctions sliders, 
ces sliders vont de 1 à 5. 1 étant la note la plus basse et 5 étant la note la plus élevé, 
les notes changent la moyenne en illustrant les étoiles en or durant l'évaluation et 
après l'envoie de celle-ci, la moyenne de la toilette et les notes vont être enregistré dans le JSON.

## Interaction côté client (JavaScript)
La gestion des sliders et de la note globale est effectuée côté client à l’aide d’un script JavaScript. 
Chaque slider met à jour dynamiquement sa valeur affichée et contribue au calcul de la moyenne globale.

La note globale est représentée visuellement par un système d'étoiles qui change en temps réel pendant l'évaluation, 
ce qui permet à l'utilisateur de voir immédiatement l'impact de ses choix avant l'envoi de la note.

# Stockage des toilettes
Les différentes toilettes de l'UQAC sont stockés dans un fichier JSON qui est chargé par l'application python lorsque nécessaire.

## Mise à jour et persistance des données
Les données des toilettes (informations et notes) sont stockées dans des fichiers
JSON. Lorsqu'un utilisateur envoie une évaluation, les nouvelles valeurs sont
enregistrées afin de mettre à jour la moyenne associée à la toilette.

Ce mode de stockage est volontairement simple et adapté à un projet académique.
Dans une version future, ces fichiers pourraient être remplacés par une base de
données afin d'améliorer la performance et la sécurité.



## Interface utilisateur et pages Web
Certaines pages du projet utilisent une interface plus interactive, notamment la page de détails d’une toilette. 
Cette page est structurée avec un layout clair, incluant un header commun au site, une section photo, 
une note globale en étoiles et plusieurs critères évalués à l'aide de sliders.

Les interactions sont gérées côté client à l'aide de JavaScript, tandis que Flask
assure la liaison entre les pages et les données stockées.