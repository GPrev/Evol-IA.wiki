# Intelligence artificielle

## Minmax

L'algorithme minmax devra être adapté pour se prêter aux particularités du jeu.

### Problème des choix simultanées
Puisque les deux adversaires choisissent leur coup en même temps, celui qui agira en deuxième n'aura pas connaissance du coup joué juste avant. On peut utiliser l'algorithme inchangé si l'on considère que l'adversaire joue en supposant que l'on prendra la solution optimale.

### Prise en compte de l'aléatoire

Dans un premier temps on utilisera des règles sans aléatoire. L'ajouter provoquera l'ajout d'un troisième type de noeud : les noeuds aléa. Leur coût sera la moyenne des coûts fils. On pourra considérer uniquement une partie des possibilités, par exemple les extrêmes et la moyenne.