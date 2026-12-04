# MASTER_WORLD_STREAMING — Chargement spatial

## Objectif
Charger les portions utiles du monde sans rompre la continuité des routes, bâtiments, acteurs et états persistants.

## Notions distinctes
- Découpage spatial : organisation logique des zones/cellules.
- Chargement : présence des données et ressources.
- Activation : simulation effective des acteurs.
- Déchargement : retrait des ressources non nécessaires.
- Persistance : conservation indépendante des états devant survivre au déchargement.

## Principes
Identifiants de cellules et frontières stables ; dépendances entre cellules voisines ; aucun acteur dupliqué ou perdu à une frontière ; distinguer acteurs temporaires, persistants et représentations visuelles ; précharger selon vitesse/direction sans supposer que le préchargement réussira toujours ; prévoir un comportement de secours.

## Technologies candidates
World Partition, HLOD et niveaux de détail sont à évaluer dans Unreal. Ils ne garantissent pas une ville crédible ni des transitions parfaites.

## Tests requis
1. Traverser chaque frontière dans les deux sens.
2. Faire demi-tour immédiatement après déchargement.
3. Vérifier les objets proches des limites.
4. Mesurer pics mémoire et temps de chargement.
5. Recharger une cellule après changement persistant.
6. Tester arrivée rapide depuis plusieurs directions.
7. Vérifier navigation et repères visuels.

## Validation
Aucune perte d'état persistant, duplication visible, rupture de navigation ou blocage sur le parcours défini. Budgets chiffrés à établir par mesure.