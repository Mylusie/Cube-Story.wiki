# Cube Story

***

## Concept : 


L'application veut répondre à une problématique qui est de : Faire aimer la lecture à des personnes qui n'en sont pas passionnées.

On vient pour cela réaliser des histoires dans un espace 3D afin que les joueurs puissent vivre un livre plus que le lire. On vient alors créer et narrer des histoires tout en mettant des interactions afin de faire en sorte que le joueur soit accroché à l'histoire. Cela va permettre de pouvoir faire connaitre d'incroyables histoires à tous même les plus réticents.

***

## Équipe : 

Notre équipe est composée de deux personnes.

### Aurore :

Autrice de l'histoire d'Iponia. Je me spécialise dans la modélisation 3D et dans l'écriture de différentes histoires. J'ai très peu utilisé l'informatique spatiale dans ma vie. La réalité virtuelle ou augmentée ne fait pas partie ma vie au quotidien, néanmoins j'aimerais intégrer cet aspect dans ma vie professionnel. Voulant devenir ingénieur en automatisme, la réalité augmentée pourrait être un véritable atout dans la conception et le contrôle d'automate et de robot. Mon intérêt pour l'informatique spatiale est de réussir à maitriser sa réalisation pour pouvoir l'intégrer dans le futur à mes projets professionnels.

De plus, si on ne parle que de notre projet actuel, aimant écrire des histoires, réalisé et concevoir une plateforme différente pour communiquer, celle-ci me servira dans le futur. Voulant partager les histoires que j'écris, Cube'Story est le livre de demain. Au lieu de lire, on va vivre l'aventure rendant l'immersion bien plus intéressante au détriment certainement de l'imagination des lecteurs. Cela n'est évidemment pas fait pour tout le monde, mais de nouvelles personnes pourront vivre ces aventures malgré leur réticence à la lecture. C'est sur ces pensées que ma motivation à réaliser cette application se repose.

### Lucas : 

Peu d'expérience en informatique spatiale, mais passionné par les nouvelles technologies en général, je souhaite profiter de ce cours d'informatique spatiale pour découvrir le fonctionnement et les nombreuses possibilités qu'offre cette technologie. Ayant une petite expérience dans la réalisation de maquettes 3D dédiées au génie civil, j'aimerais faire le lien avec l'immersion 3D afin d'en savoir plus sur l'avenir de cette technologie dans les métiers de la construction.

***
## Version Alpha :

Au départ, la version Alpha a été prévu pour contenir le menu du jeu avec un endroit pour choisir l'histoire voulu. En l'occurrence dans notre cas, la légende d'Iponia. 

### Menu : 

Le menu a été réalisé comprenant actuellement quatre boutons : Jouer - Continuer - Options - Quitter. Sur les quatre éléments, seuls deux d'entre eux ont une réelle fonction aujourd'hui qui sont :

- Le bouton "Jouer"  : Il permet d'aller dans la pièce qui vous fera choisir le jeu. Ce bouton est là pour lancer le jeu.
- Le bouton "Options" : Ce bouton vient afficher les options qui sont aujourd'hui la qualité du jeu et le son du jeu. Malheureusement, dans la version alpha, le réglage du son n'est pas tout à fait opérationnel. Le son vient régler celui du menu, mais ne règle pas tous les éléments en jeu.

### Galerie des choix :

Une fois passé le menu, on rentre dans la partie galerie des choix. C'est donc un endroit rempli de tableaux que vous pouvez sélectionner pour choisir votre histoire. Dans cette partie, nous avons mis en place un pointeur qui vient permettre de mettre en surbrillance les objets ou une interaction est possible. En l'occurrence dans la pièce, actuellement, il y a beaucoup d'objet qui se mettent en surbrillance, mais seul le tableau "Légende d'Iponia" à une réelle interaction.

Dans cette scène, on a développé un code afin de gérer les collisions avec le déplacement tout en rajoutant une voix qui vient présenter le début du jeu. Vous ne pouvez d'ailleurs pas bouger tant que la voix est en cours. Une fois que vous sélectionnez l'histoire. Vous arrivez directement dans une nouvelle scène.

### Première Scène - La vente :

Vous arrivez dans un décor médiéval avec deux personnages assis. Une voix se met à parler. Aucune véritable interaction n'est possible dans cette scène. Le travail a été de réaliser les animations des deux personnages non-joueurs. Ensuite, nous avons enregistré les voix pour rendre la scène le plus réaliste possible. Afin d'essayer de garder le plus de clarté possible, on a développé un système qui repère qui parle et vient alors allumer le personnage en temps voulu. Par exemple, si le chevalier vient parler, alors ces gants s'illuminent pour faire comprendre qu'il est l'interlocuteur. De plus, une animation d'une bourse d'argent vient s'activer en fonction de l'audio. Une fois la scène finit, vous vous téléportez a un autre endroit.

### Deuxième Scène - Le mariage : 

Le travail ici a été de reprendre les mêmes concepts d'audio et d'illumination des personnes qui parlent. Malgré tout, on vient ajouter des mouvements d'animation et non de déplacement libre. Beaucoup d'animations ont été créées pour rendre la scène vivante. L'audio étant un élément central, la configuration a pris du temps, mais le son n'est pas égal partout pour l'instant. On a développé un système de choix a un moment donnée qui crée deux chemins qu'il a fallu entièrement coder et enregistrer à l'audio.

La version Alpha ne prévoyait que le travail jusque-là. Tout a été réalisé dans les temps même si certains détails sont à ajuster et potentiellement à améliorer. La base est faite et le jeu est jouable jusqu'à cette partie de l'histoire. Malgré tout, dans la répartition des taches, il s'est avéré que nous avons très bien avancé. Aurore s'est chargé du menu et des différentes scènes alors que Lucas travaillait sur la dernière scène.


### Dernière Scène - Le manoir : 


Lucas quant à lui à travailler sur la dernière scène qui n'était pas nécessaire à la version alpha selon nos prévisions. Ainsi, Lucas a déjà réalisé l'environnement 3D du manoir qui est la scène la plus importante en termes d’espace puisque l'on peut s'y déplacer. De plus, il a également développé avec le rayon déjà mis en place des interactions comme le fait d'attraper des objets. Ensuite, il a mis en place les différentes interactions et solutions de cette scène. La scène est la plus grosse pièce parce que le joueur va pouvoir faire tout ce qu'il peut afin de sortir du manoir par deux fois. Ainsi, Lucas a déjà mis en place les solutions de la scène tout en gérant les collisions avec la gravité, ce qui n'était pas le cas avant.

En conclusion, la version Alpha a avancé bien plus que prévu dans nos prévisions puisque la scène du manoir est déjà bien entamé. Il reste encore du travail a réalisé dessus, mais les étapes primordiales ont été commencées et quasiment finalisé. La scène n'est malgré tout pas jouable et ne sera pas présenté dans la version Alpha. De plus, Lucas a développé les faces du cube afin d'aider au mieux le joueur dans ces choix et dans la prise en main du cube qui est un contrôleur un peu particulier que nous avons choisi d'utiliser.

***

## Futur Contribution :

Pour atteindre la version Beta et la version finale, il va falloir finir les interactions de la scène du manoir, ce qui va être un peu long, car on aimerait en rajouter le plus possible afin de perdre un peu le joueur. Il va falloir réaliser tous les sons et environnement audio. Les animations vont être également de la partie puisque dans l'histoire, le joueur va se faire courser par des gardes puis revenir… puis s'enfuir à nouveau et la enfin trouver un vieux monsieur qui va peut-être l'aider ? Il va falloir réaliser toute la suite de l'histoire et sa finalité. L'idée est vraiment de faire en sorte que cette scène soit un vrai monde libre et cela va demander du temps et du travail. Au final, a la fin de l'histoire, le joueur retournera dans la galerie des choix où j'espère qu'on réussira à mettre Iponia dans un des fauteuils pour une dernière interaction. Le jeu sera ensuite fini puisque nous aurons mis en place une histoire entière jouable.
