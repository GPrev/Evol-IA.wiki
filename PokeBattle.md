# PokeBattle

Cette librairie C# contient la gestion des dresseurs et des combats.
Elle est structurée de manière à être facilement utilisable par l'intelligence artificielle.

## Classes principales

### Battle

La classe gérant un combat réel. Elle demande aux intelligences (1 par joueur ou IA) de choisir leurs actions lorsque c'est nécessaire.

### Intelligence

Interface permettant de modéliser un joueur humain ou un IA, qui peut prendre des décisions dans une situation donnée.

### BattleState

Classe utilisée de manière interne par Battle ainsi que par l'intelligence artificielle (dans l'arbre). Elle permet de suivre l'état d'un combat et ses évolutions possibles.

### BattleAction

Modélise une action choisie par une intelligence pour faire avancer le combat. Ses sous-classes incluent entre autres FightAction (pour une attaque) et PokemonAction (pour un changement).

## Dépendances

* [PokeMath](https://github.com/GPrev/Evol-IA/wiki/PokeMath)