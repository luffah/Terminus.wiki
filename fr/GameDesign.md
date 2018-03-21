# Idée de Game design 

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


On répertorie ici les idées pour améliorer games design.

Méthodologie
============
{pour expliquer concretement on va prendre en exemple l'action de sauter dans un jeu de plateforme}

Chaque interaction (élément) du jeu répond aux questions suivantes de manière amusante : 
- quel retour visuel / sonore ?
    - {"boing" + posture particulière du personnage}
- quel intérèt pour la·le joueur·joueuse ?
    - quel modification de l'environnement ?
    - peut on découvrir de nouvelles choses ?
    - {en sautant sur un bloc, on peut accéder à des choses nouvelles chose; en tapant sur le bloc (aléatoire) on peut trouver des bonus qui transforme les propriétés du jeu}
 




Tout au long du jeu
===================
L'interface correspond à la ligne de commande shell (bash ou autre).

Une logique "Arcade" avec un compte de points peut être proposée, pour inciter le joueur à réaliser les tâches annexes/quêtes supplémentaires. 

Pour découvrir les touches
===========================

* jeu de labyrinthe
* tapez n'importe quel caractere pour avancer, flèche gauche pour reculer, flèche droite pour revenir en avant
* pour avancer vers le haut il faut que des caracteres soient déjà présents. Pour faire grimper le niveau, il faut taper sur Entrée
* pour avancer plus vite, appuyer sur tab
* à chaque fois, qu'on appuie sur entrée on retourne au point de départ, cependant quand on appuie sur la flèche du haut on revient au bout de la ligne

# Level Design


```json
### ######
### ######
### ######
###      #
######## #
cd _##   #

 #########
  ########
#       ##
####### ##
#####   ##
_     ####
```


