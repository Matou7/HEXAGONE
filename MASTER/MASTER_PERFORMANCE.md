# MASTER_PERFORMANCE — Performance et budgets

## Règle
Aucun objectif chiffré n'est déclaré atteint avant mesure reproductible sur une scène représentative et une machine identifiée.

## Machine de référence
Windows 11 Pro, Intel i5-12400F, 16 Go de mémoire vive, RTX 3060 Ti 8 Go. Point de départ, pas garantie de capacité pour un monde ouvert ambitieux.

## Mesures
Fréquence d'images moyenne et basses fréquences (1 %/0,1 %), temps CPU jeu/rendu, RAM/VRAM, temps et pics de chargement, acteurs actifs, appels de rendu, géométrie, éclairage, ombres, effets, densité PNJ et stabilité prolongée.

## Méthode
1. Construire une scène grise représentative.
2. Fixer résolution, réglages et parcours.
3. Répéter plusieurs passages comparables.
4. Enregistrer configuration et résultats.
5. Identifier le principal goulot avant optimisation.
6. Refaire les mêmes mesures après correction.

## Leviers possibles
Niveaux de détail, HLOD, distance d'affichage, densité adaptative, simulation hors champ, collisions simplifiées et streaming. Tester les effets secondaires.

Les seuils restent à définir après le premier prototype ; ne pas inventer de cible avant d'avoir fixé résolution et qualité.