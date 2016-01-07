# Evol'IA

Cette librairie C# a pour but de regrouper les différentes intelligences artificielles développées.
Ces dernières héritent toutes de BattleAI, lui-même implémentant Intelligene (dans la librairie [PokeRules](https://github.com/GPrev/Evol-IA/wiki/PokeRules)).

La classe **BattleDecisionState** permet aux algorithmes d'explorer l'arbre des possibilités en simulant des choix séquentiels (une action à la fois et non plusieurs). Sa méthode *GetChildren(id)* permet de récupérer les états fils après le choix d'action du joueur donné.