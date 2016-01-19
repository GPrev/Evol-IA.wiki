# Intelligence artificielle

## Minmax

L'algorithme minmax devra être adapté pour se prêter aux particularités du jeu.

### Problème des choix simultanées
Puisque les deux adversaires choisissent leur coup en même temps, celui qui agira en deuxième n'aura pas connaissance du coup joué juste avant. On peut utiliser l'algorithme inchangé si l'on considère que l'adversaire joue en supposant que l'on prendra la solution optimale.

### Prise en compte de l'aléatoire

Dans un premier temps on utilisera des règles sans aléatoire. L'ajouter provoquera l'ajout d'un troisième type de noeud : les noeuds aléa. Leur coût sera la moyenne des coûts fils. On pourra considérer uniquement une partie des possibilités, par exemple les extrêmes et la moyenne.

## Algorithmie génétique

Lors de la décision du coup, l'IA choisit en même temps que son adversaire. Pour deviner le choix de ce dernier, elle peut supposer qu'il joue aléatoirement, qu'il suppose que l'IA joue de manière optimale ou qu'il devine ses mouvements.
Ces 3 approches peuvent voter avec des coefficients qui seront fixés suite à une approche par génétique.

## Algorithmie adaptative

Une autre idée serait de regrouper plusieurs IA et de les faire voter. Leur poids de vote serait adapté à chaque tour en fonction de leur aptitude à prédire les choix de l'adversaire.

## Visualisation des arbres de recherche

La visualisation peut se faire avec graphviz.
http://www.webgraphviz.com/