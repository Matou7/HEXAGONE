# MASTER_PERFORMANCE — Performance et budgets

## Règle
Aucun objectif chiffré n'est déclaré atteint avant mesure reproductible sur une scène représentative et une machine identifiée.

## Machine de référence (banc d'essai initial relevé le 2026-12-05)
- **OS :** Windows 11 Professionnel (Build 26300).
- **Carte mère & BIOS :** ASUS TUF GAMING B760M-PLUS WIFI D4 (BIOS 1402 x64, 09/11/2023, ReSize BAR activé).
- **CPU :** Intel Core i5-12400F (6 cœurs / 12 threads).
- **RAM :** 16 Go DDR4 (1 barrette Corsair `CMK16GX4M1D3000C16` sur `DIMM_A1`, configurée à `2133 MT/s` en monocanal, profil `XMP` désactivé).
- **GPU :** NVIDIA GeForce RTX 3060 Ti (8 Go VRAM).
- **Stockage :** SSD NVMe MSI M450 500 Go (système principal) + SSD SATA Kingston SUV400 120 Go.
- **Statut :** point de départ identifié sans modification BIOS ni achat matériel ; ne constitue pas une garantie de capacité pour un monde ouvert ambitieux.

## Portabilité multi-PC Windows (exigence d'architecture)
Le PC de référence sert uniquement de premier banc de test. HEXAGONE doit pouvoir s'installer, se compiler et tourner sur d'autres PC Windows (postes de développement secondaires ou machines joueurs variées) :
- **Zéro chemin absolu lié à un poste :** aucun chemin utilisateur codé en dur (`C:\Users\...`) dans les scripts, outils ou configurations ; chemins relatifs au dépôt/projet uniquement.
- **Aucune dépendance à un réglage matériel spécifique :** le fonctionnement ne doit pas exiger d'overclocking, de profil XMP actif ni d'extensions propriétaires non standard.
- **Dépôt Git léger et reproductible :** versionner uniquement les sources, configurations et documentations ; exclure caches compilés, binaires lourds et données brutes massives pour permettre une installation propre sur un autre PC Windows.
- **Scalabilité graphique :** prévoir dès la conception des paliers de qualité réglables (distance d'affichage, ombres, résolution/mise à l'échelle, densité urbaine) pour s'adapter aux configurations Windows modestes comme plus puissantes.

## Plafonds provisoires de conception (non validés par mesure)
- **RAM jeu / moteur visée :** 5 à 7 Go (build joueur 16 Go) ; consommation totale machine à contenir sous 13 à 14 Go pour conserver 2 à 3 Go libres pour Windows 11 et les processus actifs.
- **VRAM dédiée visée :** 5 à 5,5 Go en mode Éditeur et 5 à 6 Go en build joueur (marge d'environ 2 Go sur 8 Go).
- **Découpage spatial :** ne jamais charger simultanément l'intégralité du carré `D-013` (`1 000 m × 1 000 m`) à pleine densité ; séparer zone active, zone secondaire, zone lointaine et zone inactive.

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