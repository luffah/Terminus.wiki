(Cette reflète un idée en cours de construction)

# Le jeu
* GamePlay : exploration utilisant la ligne de commande.
* Objectif du jeu : une personne ayant finit le jeu se sent capable d'utiliser la ligne de commande avec un terminal GNU/Linux pour gérer les dossiers; compiler et lancer des applications.
* Genre scénaristique : Aventure; Science-fiction; Comédie / Parodie

## Thèmes abordés
* Lutte contre un antagoniste tout puissant;
* Parodie des rôles 'administrateur' et 'utilisateur' sous GNU/Linux;
* (Magie;)
* Entraide.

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

# Éléments de l'intrigue 
## Le Système
Chacun individu (programme) est un système permettant au macro-système d'exister.
Quelques uns sont les fondements. Tous sont remplaçables, par des individus à compétences équivalenetes.


Les individus sont contraints par les ressources :

* l'espace occupé
* l'utilisation de l'instant du macro-système

## Naissance des individus
Il faut passer par le portail pour "naître" et attendre quelques secondes pour l'inscription au registre se fasse (par un préposé).
À ce moment, le lieu pouvant être décrit comme la maison de l'individu est défini.

## Disparition/Mort des individus
La mort se traduit par une déinscription au registre, elle se caractérise par l'oubli.
Seul les écrits font exception à cela.

## Les droits
Les droits représentent ce qu'un individu est capable de faire.
Il est impossible d'outrepasser ses droits.

## Sudo
Si l'autorisation a été effectué, il est possible d'utiliser d'utiliser `sudo` pour outrepasser ses droits.
Bien entendu, rare sont les personnes au courant de cela.

## Les commandes
"Rien ne se fait, tout s'ordonne."


Aucun individu, n'existe sans un autre.
Se déplacer, ou déplacer autre chose se fera en faisant appel à d'autres individus.

# Description du scénario avec des outils de construction d'histoire

Le jeu est une parodie des aventures de sciences fictions, des rôles unix et des RPG pseudo médiévaux.
Dans un premier temps on fait passer la structure de l'histoire pour un quelque chose de simplement manichéen.


Dans ce sens, le schéma du sujet qui poursuit un quête simple (actanciel).


Le DESTINATEUR demande au HÉROS d'aller chercher un OBJET pour sauver le DESTINATAIRE.
Dans sa quête, le SUJET reçoit l'aide d'ADJUVANTS et doit combattre les OPPOSANTS.


Ensuite, on complexifie l'histoire pour enlever le côté manichéen.

## L'histoire concrète
* SUJET : enfant
* OBJET : effacer le fichier et retourner dans le monde réel (son vrai chez soi)
* DESTINATEUR : enfant
* DESTINATAIRE : enfant
* ADJUVANTS (pourquoi cette aide ?): indirectement les habitants du système
* OPPOSANTS (pourquoi ? quel conflit ?): l'admin ET l'incapacité à utiliser le système
* Morale :
    * sudo : inutile de pouvoir utiliser des commandes puissantes si on ne sait pas ce que ça fait
    * pouvoir de la créativité
    * (pouvoir de l'amitié comme dans UnderTale)

## L'histoire expliquée par l'admin
* OBJETS : sudo script - commande secrète pour se débarasser des trolls qui tyranisent la village
* DESTINATEUR : un vieil homme (l'admin)
* DESTINATAIRE : le système
* ADJUVANTS : habitants du système; (notamment ceux de Terminus)
* OPPOSANTS : les trolls (habitants du système mis à l'écart)
* Plan machiavélique :
    * le sujet arrive dans Terminus;
    * les habitants lui expliquent que les trolls et leur chef tyrannise le village;
    * il y a un enfant à sauver;
    * le sujet sauve l'enfant et entre dans le repère des Trolls pour trouver des indices;
    * après une énigme assez simple, le sujet trouve le "sudo"
    * lorsque "sudo" est lancé; toute chose dans le repère des Trolls est exterminée; 
    * le sujet est bloqué; enfin débarrassé !

## L'histoire expliquée par les habitants du système
* OBJETS : sudo - commande secrète pour défaire l'admin - (en fait piégée)
* DESTINATEUR : habitants du système
* DESTINATAIRE : le système
* ADJUVANTS : habitants du système; (notamment Rat)
* OPPOSANTS : le méchant (l'admin) ET les trolls

## L'histoire expliquée des rebelles
* OBJETS : sudo - commande secrète pour défaire l'admin - (en fait piégée)
* DESTINATEUR : habitants du système
* DESTINATAIRE : le système
* ADJUVANTS : habitants du système; (notamment Rat et les rebelles)
* OPPOSANTS : le méchant (l'admin) ET les trolls

# Idée concrète (Story Line)
## Où ça se passe ?
Le jeu commence dans une "Réalité" virtuelle avec des notions de déplacements similaire au notre.
Ensuite, la situation s'emballe et le protagoniste est transporté dans un autre univers : le "Système".

Le Système est une contrée fantaisiste (avec sa propre histoire et ses propres propriétés physiques).
On y trouve le village nommé Terminus.

## Qui sont les personnages principaux ?
### Sure (nom paramétrable) 
* Univers : "Système" et "Réalité"
* Origine du nom ? anagramme de 'User'
* Qui c'est ? le personnage principal; un enfant; 
* Pourquoi ? Motivations ? amnésie; sentiment de venir d'autre monde; perdu dans un monde inconnu avec des règles différentes; quête personnelle
* Avec quoi ? Son mode d'action ? utilise la ligne de commande pour se déplacer, et intéragir avec l'environnement

### Sure (nom paramétrable) - intro - en dehors du système
* Pourquoi ? Motivations ? cyber-harcelemment (photo outrageante sur tous les postes informatiques); extérioser sa colère et son désarroie;
* Avec quoi ? Son mode d'action ?  destructions des ordinateurs avec des coups de pieds et poids; (et injures sataniques)

### Mandi
* Univers : "Système" et "Réalité"
* Origine du nom ? (anagramme de 'Admin')
* Qui c'est ? le «méchant» administrateur système de la salle informatique de l'école;
* Pourquoi ? Motivations ? protéger son parc informatique; se débarasser des personnes génantes
* Ses points faibles ? procédures; doit rendre des comptes au chef d'établissement
* Avec quoi ? Son mode d'action ? emprisonnement et suppression

### Rat
* Univers : "Système"
* Origine du nom ? 'rat riots' est l'anagramme de la partie 'istrator' dans Administrator
* Qui c'est ? personnage secondaire; alter-égo de Mandi en désaccord avec les méthodes de l'admin
* Pourquoi ? Motivations ? protéger les données de Terminus
* Avec quoi ? Son mode d'action ? messages (mesg/talk); aide le protagoniste secrètement dans sa quête

## L'objectif

Sortie de Terminus; confrontation entre Sure et Mandi.

## Les autres personnages par lieux (décors et figurant ?)

Les personnages suivants se situent tous dans l'univers "Système", il faut penser ces personnages comme étant des fichiers executable (programmes) qui seront interprétés différemment par `cat`, `ls` et `./` (lancement du programme).


### Le monde de transition

C'est là qu'apparait Sure avant d'entrer dans Terminus.


Commandes ou fichiers types à découvrir : cd, ls, mv, ./(executable)


On trouve dans ce monde les personnages suivants :

* Le coquillage (Palourde) : qui explique les bases aux nouveaux 
* Le prof de l'académie des Bots : qui instruit les nouveaux
* Le poney : qui guide les nouveaux jusqu'à la grotte qui permet d'accéder au village de Terminus

Deux personnages inconnu des autres sont là :

* Le vieil homme, d'apparence bienveillante, il s'agit en fait de l'admin
* Le rat : caché avant le portail

### Le village de Terminus

Terminus est structuré comme une petite ville pleine de richesses.
Sure est ici pris pour un nouveau citoyen de Terminus, à cause de sa sortie du Portail des naissances.
Il y a un centre ville et des habitations en campagne.
L'apparence des habitants est similaire aux humains et animaux connus dans le monde non-virtuel.


Commandes ou fichiers types à découvrir : touch, cp, rm, mkdir, unzip


On trouve les personnages suivants dans le centre ville :

* le maire : un canard plein de sagesse
* le centenaire  au courant des dernières nouvelles
* la mère dont l'enfant a été kidnappé : elle est venu au centre-village pour trouver de l'aide
* l'artisane : très occupée dans ses réalisations de pointe, elle est habituellement aidée par son assistant, lequel semble aussi avoir disparu.
* le marchand : malgré le malaise qui vous prend quand vous rencontrer ce vendeur, vous ferez de bonnes affaire avec lui
* le bibliothécaire 
* le lutin Grep 

Et à la périphérie, on a :

* Le père (ou autre mère) de l'enfant kidnappé il est resté devant sa maison en ruine, impuissant, ne sachant pas si sa femme, partie cherché de l'aide est en sécurité  
* le cultivateur de maïs qui n'a plus qu'un épis et qui risque de mourir de faim


### Le repère des trolls

Anciens habitants de Terminus modifiés pour apparaître différents et grotesques.
La modification opérée par l'admin rend leurs interactions inattendues.


Commandes ou fichiers types à découvrir : Readme


On trouve les personnages suivants :

* Troll #1 :
* Troll #2 : bloque le passage
* Troll #3 :
* Enfant kidnappé : il n'a pas l'air en point du tout, et vous vous ressemblez comme deux gouttes d'eau

### La forêt en chantier

Accessible après être sorti du repère des trolls (`cd ~`).
Ici les habitants se partage les tâches pour transportés les matières pour nourrir les plantes.


Commandes ou fichiers types à découvrir : make, Makefile


On trouve les personnages suivants :

* Bug : c'est l'inspecteur des travaux fini
* Testeur de litière

### La racine
La racine atteint toute chose existante (à conditions de suivres les bons embranchements).


### Le nid des rebelles

C'est ici que vivent celles et ceux qui ont échappé à la trollification.

L'existence même du lieu peut impliqué qu'il y a un traite dans Terminus, mais il ne faut pas oublier que l'admin est omniscient.


### Le cœur (ou noyau du système)
Ses battements définissent ce qu'est l'instant, ce qu'est le ciel et ce qu'est la lumière.


### Le donjon de l'admin

Accessible en faisant `cd /root`; on y trouve l'antagoniste, mais aussi de nombreux individus modifiés.


## Comment ça commence ? Comment est placé le décor ?
Le protagoniste arrive dans une salle informatique (école) et découvre qu'une photo diffamante a été mise sur tous les postes.

Son but est alors de détruire les ordi de la salle informatique.
L'univers se créé à la suite à une erreur informatique au démarrage d'un ordinateur vandalisé par la·le protagoniste qui est à cet instant emprisonné·e dans le système.
(on peut alors suspecter la machine de vouloir se venger).

Vient alors un accueil, comme si on venait de naître dans ce monde pour ensuite être projeté dans le village de Terminus.

## Comment ça finit ?
On découvre que c'est l'admin système qui a emprisonné le protagoniste dans Terminus.
Son but était de se débarrasser des gêneurs pour protéger son parc informatique et aussi de garder secret des fichiers qui lui donnerait mauvaise réputation.


La·le protagoniste déjoue les pièges de l'admin système, en acquérant les mêmes "pouvoirs".


On découvre les fichiers gênants qui montre la ressemblance entre le protagoniste et l'antagoniste.


Finalement, il est possible de choisir entre retourner dans le monde physique (on découvre alors après des test ADN le lien de parenté des protagonistes), ou se s'introduire dans d'autres systèmes (liens vers des sites de hacking à l'issue d'un petit générique de fin).


### Fins de jeux alternatives
* Utilisation de la commandes 'sudo exit'; qui propose d'obtenir d'aller directement à la fin (séquence test ADN ?).

## Quel est le conflit entre protagoniste(s) et antagoniste(s) ?
* Sure ne sait pas trop quel est son rôle, mais dans sa quête pour se retrouver sa mémoire, elle·il est entrainé·e à venir en aide aux personnes rencontrées.
* Mandi qui cherche à détruire Terminus tant que Sure y est présent·e. Ainsi ce dernier finira perdu dans le système et laissera son parc informatique tranquille. On croisera ce personnage au début du jeu, pour donner au protagoniste 'man' et 'help' car c'est son devoir d'admin système.
* Rat est le résultat d'un dédoublement de personnalité de l'administrateur·trice système qui cherche à sauver Terminus.
