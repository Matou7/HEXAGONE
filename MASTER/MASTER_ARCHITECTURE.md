# MASTER_ARCHITECTURE — Architecture cible

## Principes
Séparer règles de jeu, simulation, représentation du monde, présentation, persistance et outils. Favoriser les systèmes explicites, testables et faiblement couplés. Aucun service distant ne doit être nécessaire au solo.

## Couches logiques
1. Noyau : état de session, progression, règles globales, horloge.
2. Simulation : acteurs, comportements, interactions, événements.
3. Monde : géographie, quartiers, cellules, routes et navigation.
4. Présentation : caméra, animation, audio, effets et interface.
5. Persistance : sauvegardes versionnées, migration et restauration.
6. Outils : import, génération, validation et profilage.

## Répartition Unreal envisagée
C++ pour contrats de données, identifiants, persistance et règles critiques. Blueprints pour assemblage, prototypage et logique de présentation. Données configurables versionnées, sans les détourner en base relationnelle.

## Chargement spatial
World Partition, HLOD et PCG sont des candidats, pas des solutions validées. Les tester sur la zone pilote : frontières, mémoire, transitions, cohérence et temps de chargement.

## Flux
Sources géographiques/ressources → contrôle de provenance → import/validation → monde préparé → chargement spatial → simulation → événements persistants → sauvegarde.

## Décisions ouvertes
Version Unreal (`I-001`, évaluée selon 6 critères — compatibilité matérielle, RAM/VRAM, stabilité, coût `0 €`, flux solo `C++` / `Blueprints`, portabilité Windows — et 3 niveaux d'arbitrage, sans version sélectionnée à ce stade), navigation/circulation, densité des PNJ, formats géographiques, stratégie de sauvegarde et budgets de performance. Aucun fichier Unreal factice n'est créé dans ce dépôt et `Phase 1` reste verrouillée.
