Le jeu **Terminus** a pour objectif pédagogique d'aider les joueurs-joueuses à prendre en main la ligne de commande (ou _CLI_ pour _Command-Line Interface_), qui est un réel outil pour reprendre le contrôle de son ordinateur. 

Cette page réunit les réflexions sur les objectifs pédagogiques du jeu : 
* qu'est-ce qu'on apprend ?
* à quel rythme ?
* avec quel niveau de détails ?

Ces objectifs serviront de base au [scénario du jeu](https://github.com/luffah/Terminus/wiki/Scenario), et pour concevoir des [phases tutorielles](https://github.com/luffah/Terminus/wiki/Apprentissage_des_commandes) et des [épreuves](https://github.com/luffah/Terminus/wiki/Enigmes) adaptées.

Pour contribuer, voir les [règles d'éditions](https://github.com/luffah/Terminus/wiki/Règles-de-contributions).
```
TÂCHES RELATIVES À LA PAGE
[x] Création
[x] Ajout des idées - ici, tu tutoies
[ ] Idées en cours de maturations - ici, tu tutoies
[ ] Validation

[ ] Mis en oeuvre des commandes 
```
### Structuration des objectifs
On réunit les objectifs par "niveau" pour construire l'avancée de l'utilisateur-utilisatrice.

La règle tacite est que **le conclusion du jeu doit permettre d'atteindre un niveau de base**.
Les savoirs-faire plus spécifiques font l'objet de quêtes annexes (soit intégrés dans le jeu de base soit en extension).

##### Comment faire que le·la joueur·euse s'habitue aux pratiques telles que le complètement avec la touche Tab ?
Pour attirer l'attention sur les notions d'historiques et sur les raccourcis claviers les plus utilisés, tu devras peut-être conçevoir de minijeux.

##### Comment faire un lien avec le monde réel ?
Pour mettre en pratique les commandes sur un **vrai** système, tu peux : 
* à la fin de chaque niveau, suggérer de "faire une pause" et aller tester les commandes ailleurs.
* à la fin du jeu ou de la quềte, renvoyer sur des sites, jeux ou outils relatifs aux savoirs-faire explorés

##### Quel public pour l'objectif ?
Le jeu de base s'adresse à tous les publics suivants.
* Personnes sachant lire de manière autonome, mais peu habituées aux ordinateurs de bureaux.
* Personnes découvrant GNU/linux, utilisant déjà une interface graphique.
* Utilisateur·ice·s confirmé·e·s souhaitant revoir les bases ou faire un atelier découverte.
* (avec lecteur d'écran) Personnes malvoyantes.
* (avec lecteur d'écran) Personnes déscolarisées, peu habiles avec un clavier.

Pour les quêtes annexes, on fera attention à rester inclusif tant que cela reste pertinent.
En cas de prérequis à une quête annexe, tu veillera à les indiquer afin de consolider le flux narratif.
(Il s'agit d'éviter que la quête ne soit accessible qu'en déambulant par hazard dans des espaces/lieux liés à un passage de l'histoire passé)

##### Et techniquement parlant, quel profils utilisateurs ?
1. Utilisateur·trice dans environnement "verrouillé"
2. Utilisateur·trice administrateur·trice de sa machine (débutant)

# Les choses à faire découvrir
## Types de commandes
### Niveau 1
* Système de fichiers
* Modification des fichiers, dossiers et droits
* Les bases du shell : ce qui est puissant

### Niveau 2
* ? gestion des utilisateurs et groupes ?
* ? gestion du réseau et interfaces ?
* ? gestion des disques ?
*  Installation de nouveaux paquets et applications

### Niveau 3
*  Utilisation de PIP (hors mode admin)

Parmi les objectifs ultérieurs, on peut s'inspirer des commandes notées sur le [Cube Pense-Bête pour Ubuntu](http://www.progeek.fr/cube-pense-bete-pour-distribution-linux/).

## Concepts à faire découvrir
* Toute donnée est liée à un fichier
* La prise en main du Terminal et de ses commandes
    * Utilisation des instructions du Shell : `cd`, `pwd` ,`alias`, `fg`, `for; do; done` , `if; then; else; fi`, `pushd`... bref tout ce que l'on trouve avec l'aide du Shell utilisé (`help` pour `bash`; `man sh` pour `sh`).
    * Utilisation des programmes présents dans le PATH : `ls`, `man` ou `whatis`, `chmod`, `find`
    * Utilisation de programmes locaux : `./hello_word.sh`
* [ optionnel ] Les base de configuration du Shell
    * Le PATH (listes des répertoires contenant des programmes)
* [ optionnel ] Structure d'un projet : readme, MakeFile ...
* [ optionnel++ ] Configuration d'un système, par exemple un Raspberry ...


## Ce qui doit être implémenté par le jeu
### Commandes

| Commandes             | Niveau | Utilisable     | Intégré au jeu | Comm. |
| :---:                 | ---    | ---:           | ---     | ---   |
| ls                    | 1      | Oui            |         |       |
| cd                    | 1      | Oui            |         |       |
| popd et pushd         | 3      | Oui            |         | alternative à cd (bash) |
| pwd                   | 1      | Oui            |         |       |
| mv                    | 1      | Oui            |         |       |
| rm                    | 1      | Oui            |         |       |
| cat                   | 1      | Oui            |         |       |
| grep                  | 1      | Oui            |         |       |
| touch                 | 1      | Oui            |         |       |
| mkdir                 | 1      | Oui            |         |       |
| less                  | 1      | Oui            |         |       |
| unzip                 | 2      | Oui            |         |       |
| exit                  | 2      | Oui            |         |       |
| ./                    | 1      | Oui            |         |       |
| sudo                  | 1      | Sans effet     |         |       |
| help                  | 1      | Oui            |         |       |
| man                   | 1      | Oui            |         |       |
| alias                 | 2      | Non            |         |       |
| ps                    | 2      | Non            |         | que sera t il affiché ?      |
| install               | 3      | Non            |         | alternative à touch et à mkdir  |
| whatis                | 2      | Pas encore     |         |       |
| history               | 1      | Pas encore     |         |       |
| fc                    | 1      | Pas encore     |         |       |
| which                 | 2      | Pas encore     |         |       |
| apt                   | 2      | Pas encore     |         |       |
| passwd                | 2      | Pas encore     |         |       |
| useradd               | 2      | Pas encore     |         |       |
| chmod                 | 2      | Pas encore     |         |       |
| pipe `\| `            | 2      | Pas encore     |         |       |
| redirections  `<` `>` | 2      | Pas encore     |         |       |
|                       |        |                |         |       |

### Facilités du shell

| Concept               | Niveau | Utilisable     | Intégré au jeu | Comm. |
| :---:                 | ---    | ---:           | ---     | ---   |
| Fleches               | 1      | Oui            |         |       |
| *                     | 1      | Oui            |         |       |
| [ab]                  | 1      | Pas encore,Todo|         |       |
| {alpha,beta}          | 1      | Pas encore,Todo|         |       |
| <Tab>                 | 1      | Oui            |         |       |
| <Ctrl+r>  et !!       | 1      | Pas encore     |         |       |
| <Alt-Backspace>       | 2      | Pas encore     |         |       |
| <Ctrl+Flèches>        | 2      | Pas encore     |         |       |
| <Ctrl+a>              | 2      | Pas encore     |         |       |
| <Ctrl+e>              | 2      | Pas encore     |         |       |
| <Ctrl+u>              | 2      | Pas encore     |         |       |
