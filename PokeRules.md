# PokeRules

Cette librairie de classes regroupe le contenu des anciennes librairies PoekMath et PokeBattle.
Elle contient la gestion des dresseurs et des combats.

## Classes Principales

### Battle

La classe gérant un combat réel. Elle demande aux intelligences (1 par joueur ou IA) de choisir leurs actions lorsque c'est nécessaire.

### Intelligence

Interface permettant de modéliser un joueur humain ou un IA, qui peut prendre des décisions dans une situation donnée.
Elle est implémentée dans la librairie [Evol'IA](https://github.com/GPrev/Evol-IA/wiki/Evol'IA).

### BattleState

Classe utilisée de manière interne par Battle ainsi que par l'intelligence artificielle (dans l'arbre). Elle permet de suivre l'état d'un combat et ses évolutions possibles.
Ses fonctions principales sont :
- *GetNextActions(id)* : Permet de récupérer la liste des actions possibles pour un joueur donné.
- *CanMakeActions(list)* : Permet de savoir si la liste des actions donnée (une action par joueur) est valide.
- *MakeActions(list)* : Permet d'appliquer les actions données.
- *Clone()* : Permet de cloner l'état. Clone également tous les objets (Pokemon, dresseurs...) référencés. Le type de retour étant *object*, il faudra le caster comme suit : `BattleState newState = myState.Clone() as BattleState`


### BattleAction

Modélise une action choisie par une intelligence pour faire avancer le combat. Ses sous-classes incluent entre autres FightAction (pour une attaque) et PokemonAction (pour un changement).