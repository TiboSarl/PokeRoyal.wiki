# Pokemon

## Concept

On va séparer les données d'une espèce de Pokémon et les donnée d'un pokémon unique.

Une espèce Pokémon possède : 
- un nom d'espèce
-  un/des types
-  des statistiques de base
- possiblement une évolution
- un/des talents
-  d'une courbe d'expérience
-  une liste d'attaque apprenables (par montée de niveau et par CT/CS)
-  un nombre d'EV donné lorsqu'un Pokémon de cette espèce est tué
-  un nombre d'expérience de base
-  un groupe d'oeuf (possiblement pas utile sur ce jeu)

Un Pokémon en lui même possède : 
-  un niveau
-  un sexe
-  des statistiques courantes 
- son talent courant
-  possiblement un surnom
- d'une nature qui influe ses statistiques
-  des IVs aléatoires de 0 à 31
-  des EVs qui sont récupérés lors de la récolte d'expérience
-  peut porter un objet

### Type

Le type du pokémon va venir jouer sur ses résistances et faiblesses en combat. Par exemple, un Pokémon Feu va prendre 2x plus de dégâts d'une attaque Eau. Par contre, un Pokémon Eau va prendre 0.5x dégâts sur une attaque Feu. Enfin, certains types sont immunisés à d'autres types, le type Spectre ne craint ni les attaques Combat, ni les attaques normales. </br>

Le type du Pokémon va aussi venir influer sur la puissance des attaques d'un Pokémon. Un Pokémon Feu qui utilise une attaque Feu va obtenir un boost multiplicatif de 1.5 de puissance. C'est le STAB Same Type Attack Bonus.

### Attaque

Une Attaque est utilisable durant un combat Pokémon. </br>
Elle possède : 
- un type
- capacité physique, spéciale ou de statut
- une puissance
- une précision
- un nombre d'utilisation
- un taux de critique
- possiblement un effet
- une description

### Talent

Le talent est considéré comme un passif du Pokémon, il peut avoir des effets multiples.

### Statistiques

Les statistiques vont venir influer sur plusieurs éléments des combats. </br>

Ils sont calculés comme suivi : 
- PV = ( ( IV + 2 x Base + (EV / 4) ) x Niveau / 100 ) + Niveau + 10
- Stat = ( ( ( IV + 2 x Base + (EV / 4) ) x Niveau / 100 ) + 5 ) x Nature

### Nature

La nature d'un Pokémon est aléatoire. Elle vient augmenter de 10 % une certaine statistique et diminuer une autre de 10%.


