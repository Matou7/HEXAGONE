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

Aucun seuil de performance n'est considéré comme validé avant exécution reproductible et archivage d'une fiche de preuve complète.

- **P1-01 — Environnement & projet vide :** relevé de la build exacte et du canal `Windows 11 Pro` (`26300`), du pilote GPU, de l'état `16 Go` DDR4 (`2133 MT/s` sans XMP), de la version candidate (`UE 5.8` prioritaire ou `UE 5.7` repli ; `UE 5.9 Preview` exclue), de l'emplacement du `DDC` local (`NVMe` vs `SATA`), et de la RAM/VRAM au repos.
- **P1-02 — Compilation shaders & `C++` :** durée, charge CPU (`i5-12400F` 6 cœurs / 12 threads) et pic RAM machine sur compilation initiale puis incrémentale.
- **P1-03 — RAM & VRAM sur scène grise `D-013` :**
  - *Conditions géométriques :* scène grise calibrée sur `D-013` (`1 000 m × 1 000 m`, `EPSG:2154`) selon la hiérarchie `Zone A` (volumes simples du bassin/monument `D-011`/`D-013` et débouchés principaux), `Zone B` (gabarits modulaires répétitifs avec collisions simples) et `Zone C` (silhouettes simplifiées), sans obliger à modéliser toute la ville d'emblée ni importer de données massives.
  - *Parcours et passes :* itinéraire déterministe fixe (`Zone A` → `Zone B` → limite `Zone C` → retour `Zone A`) distinguant explicitement la **passe à froid** (premier lancement après ouverture du projet/niveau avant mise en cache d'exécution) et la **passe à chaud** (répétition immédiate sur niveau déjà chargé).
  - *Profils graphiques et mesures :* consigner exactement les paramètres disponibles et actifs pour chaque profil en comparant un **profil sobre** (scalabilité adaptée aux `8 Go` VRAM) face à un **profil moderne** (`Lumen`, `Nanite`, `VSM`). Le profil moderne n'est **pas** une obligation de production ; si une fonctionnalité est indisponible ou incompatible sur une configuration donnée, consigner explicitement son indisponibilité sans modifier silencieusement le protocole. Relever RAM totale, RAM processus, VRAM dédiée (`RTX 3060 Ti 8 Go`), FPS moyen, `1 %` / `0,1 %` lows et temps CPU jeu/rendu.
- **P1-04 — Stabilité prolongée de l'éditeur :**
  - *Procédure et répétitions :* fixer et consigner avant chaque campagne la durée nominale de session et le nombre de répétitions éditeur ↔ Play-In-Editor (PIE) (sans inventer de valeur avant le lancement), incluant ouverture, sauvegarde d'assets, navigation et retours éditeur.
  - *Observations de stabilité :* distinguer explicitement **crash** (arrêt brutal éditeur/PIE ou erreur fatale `D3D12`/`RHI`), **gel** (blocage prolongé de l'interface), **pagination disque** (saturation de la RAM physique `16 Go` DDR4 `2133 MT/s` entraînant un basculement massif sur fichier d'échange) et **simple ralentissement** ponctuel, tout en relevant l'évolution RAM/VRAM début/milieu/fin de session.
- **P1-05 — Chargement & déchargement des cellules (`I-006`) :**
  - *Quatre manœuvres encadrées :* sur grille `World Partition` aux paramètres consignés (taille de cellule et portée de chargement), exécuter séparément : (1) traversée linéaire continue de plusieurs cellules, (2) éloignement au-delà de la portée puis retour pour vérifier le déchargement/rechargement, (3) approche progressive d'une zone dense (`Zone B` → `Zone A`) pour observer le préchargement et les entrées/sorties disque (`NVMe` vs `SATA`), et (4) demi-tours rapides en limite de cellule.
  - *Séparation des essais :* distinguer nettement les **traversées nominales de référence** des **essais avec charge concurrente disque/CPU** (tests de résistance de récupération après retard), sans jamais mélanger leurs mesures.
- **P1-06 — Systèmes candidats (`World Partition`, `HLOD`, `PCG`) :**
  - *Répétabilité :* exécuter deux passes identiques d'un même graphe `PCG` non destructif (mêmes graines, paramètres, volumes et entrées, après nettoyage des sorties entre passes) et deux constructions `HLOD` régionales dans des conditions identiques, en relevant durée, pic mémoire, empreinte disque et identité des sorties selon une **méthode de comparaison explicitement documentée** dans la fiche de preuve (comptage d'instances, transformations `position`/`rotation`/`échelle`, emprise).
  - *Distinction d'identité :* ne pas assimiler automatiquement l'identité technique des instances générées par `PCG` aux **identifiants logiques persistants `I-007`** (régis par la `Stratégie A` et la règle de non-écrasement silencieux sur collision).
- **P1-07 — Portabilité multi-PC Windows (`I-009`) :**
  - *Inventaire matériel :* relever systématiquement OS/build exacte, CPU, capacité/fréquence RAM, GPU/VRAM, stockage et version moteur de chaque machine testée.
  - *Deux niveaux de vérification :* (1) **clone propre sur le poste de référence** (dépôt cloné sans dossiers locaux `Saved`, `Intermediate`, `DerivedDataCache`, `Binaries` ni chemins absolus, sans exiger `XMP`) — cette étape valide uniquement la **reproductibilité d'installation** et reste **provisoire** ; (2) **véritable validation de portabilité multi-PC** exécutée sur un second matériel Windows distinct avec profils de scalabilité adaptés et consignée dans `Docs/PERFORMANCE/README.md` (sans présumer d'un stockage Git des journaux bruts).

Aucune campagne `P1-01` à `P1-07` n'est déclarée exécutée ou réussie tant que sa fiche de preuve complète n'est pas consignée dans le dépôt.
