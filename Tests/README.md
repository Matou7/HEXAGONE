# Stratégie de tests

## Niveaux
- Unitaires : règles et transformations de données.
- Intégration : échanges entre systèmes.
- Monde : frontières, navigation, streaming et persistance.
- Session : sauvegarde, reprise et stabilité prolongée.
- Performance : mesures reproductibles sur scènes fixes.

## Fiche de preuve
Pour chaque campagne : identifiant, date, révision, environnement, version moteur, procédure, résultat, anomalies et éléments utiles.

Un test non exécuté ne doit jamais être marqué réussi. Un résultat manuel doit être identifié comme tel.

## Protocole préparatoire de validation pratique Phase 1 (verrouillé / non exécuté)

Ce protocole s'applique **uniquement** après décision explicite du propriétaire d'ouvrir la `Phase 1` (`Phase 0` clôturée avec réserves ; aucun test exécuté à ce stade ; aucun seuil chiffré inventé avant mesure).

- **P1-01 — Environnement & projet vide :** relevé de la build exacte et du canal `Windows 11 Pro` (`26300`), du pilote GPU, de l'état `16 Go` DDR4 (`2133 MT/s` sans XMP), de la version candidate (`UE 5.8` prioritaire ou `UE 5.7` repli ; `UE 5.9 Preview` exclue), de l'emplacement du `DDC` local (`NVMe` vs `SATA`), et de la RAM/VRAM au repos.
- **P1-02 — Compilation shaders & `C++` :** durée, charge CPU (`i5-12400F` 6 cœurs / 12 threads) et pic RAM machine sur compilation initiale puis incrémentale.
- **P1-03 — RAM & VRAM sur scène grise `D-013` :** mesures reproductibles (RAM totale, RAM processus, VRAM dédiée `RTX 3060 Ti 8 Go`, FPS moyen, `1 %` / `0,1 %` lows, temps CPU jeu/rendu) sur parcours et réglages fixés (`1 000 m × 1 000 m`, `EPSG:2154`, `Zone A / B / C`), en comparant l'impact des fonctionnalités graphiques (`Lumen`, `Nanite`, `VSM`) face aux profils de scalabilité allégés.
- **P1-04 — Stabilité prolongée de l'éditeur :** session continue d'édition, sauvegarde d'assets et exécution PIE sans crash, gel ni dérive mémoire.
- **P1-05 — Chargement & déchargement des cellules (`I-006`) :** temps, pics ressources et continuité lors des transitions de cellules et demi-tours rapides.
- **P1-06 — Systèmes candidats (`World Partition`, `HLOD`, `PCG`) :** comportement, empreinte mémoire/disque et déterminisme sur génération `HLOD` régionale et graphe `PCG` contrôlé non destructif.
- **P1-07 — Portabilité multi-PC Windows (`I-009`) :** ouverture et exécution depuis un clone propre sans caches préexistants ni chemins absolus, avec profils de scalabilité fonctionnels sur d'autres configurations Windows.

Aucune campagne `P1-01` à `P1-07` n'est déclarée exécutée ou réussie tant que sa fiche de preuve complète n'est pas consignée dans le dépôt.
