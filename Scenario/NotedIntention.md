# Le jeu
* GamePlay : exploration, utilisant la ligne de commande (texte)
* Objectif du jeu : une personne ayant fini le jeu devrait se sentir capable d'utiliser la ligne de commande avec un terminal GNU/Linux, en lien avec les [objectifs pédagogiques](https://github.com/luffah/Terminus/wiki/P%C3%A9dagogie).
* Genre scénaristique : Aventure; Science-fiction; Comédie / Parodie

## Thèmes abordés
* Lutte contre un antagoniste tout puissant;
* Parodie des rôles 'administrateur' et 'utilisateur' sous GNU/Linux;
* (Magie)
* Entraide.

# Description du scénario avec des outils de construction d'histoire

Le jeu est une parodie des aventures de science-fiction, des rôles UNIX et des RPG pseudo médiévaux.
Dans un premier temps on fait passer la structure de l'histoire pour un quelque chose de simplement manichéen.

Dans ce sens, le schéma du sujet qui poursuit une quête simple (actanciel).

Le DESTINATEUR demande au HÉROS d'aller chercher un OBJET pour sauver le DESTINATAIRE.
Dans sa quête, le SUJET reçoit l'aide d'ADJUVANTS et doit combattre les OPPOSANTS.

Ensuite, on complexifie l'histoire pour enlever le côté manichéen.

## Publics
* Personnes sachant lire de manière autonome, mais peu habituées aux ordinateurs de bureaux.
* Personnes découvrant GNU/linux, utilisant déjà une interface graphique.
* Utilisateur·ice·s confirmé·e·s souhaitant faire un atelier découverte.
* (avec lecteur d'écran) Personnes déscolarisées, peu habiles avec un clavier.

## Idée de Game design 

La "Gamification" du terminal se base, d'une part :

* sur les raisons qui rendent son utilisation ennuyeuse :
    * utilisation purement analytique : implication émotionnelle;
    * pas de raison de s'y mettre : récompenses et histoire; 
    * pas de retours visuels : des images et des sons pour l'ambiance;
    * peur de casser le système : univers verrouillé;
* sur ce qui rend la ligne de commande intéressante :
    * liberté d'action;
    * autocompletion qui dépile des possibilités ad-hoc;
    * (possibilité de faire des scripts).

L'univers du terminal est représentable dans un jeu :

* système de fichier : lieux, personnages, et objets
* commandes : actions du jeu
* les pages de "man" : un manuel d'utilisation magique

Parce que l'interface est similaire, on choisit le format du jeux d'aventure textuel:

* exploration et résolution d'énigmes en ligne de commande ;
* ce genre vidéo ludique demande seulement du bon sens et peu de curiosité.

## Contraintes
### (Dés)engagement social

Un esprit non violent et inclusif :

* Genre et apparence neutre de l'avatar;
* Contre violence orthographique : Féminisation des textes;
* Capitalisme en option : le concept d'argent est présent dans le jeu, mais il peut facilement être contourné;
* Tous être "vivant" est une personne qui mérite considération.

### Accessibilité
Le jeu doit être utilisable par des personnes malvoyantes disposant d’un lecteur d’écran.

### Ouvertures techniques
Afin, de garder l'attention du joueur sur des pratiques particulière (par exemple l'appui sur la touche Tab),
on permet des modes de jeux "parasites" (mini-jeux) dans le jeu principal.
