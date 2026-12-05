# MASTER_DECISIONS — Journal des décisions

Les décisions sont ajoutées sans effacer l'historique. Une décision remplacée est marquée comme telle.

| ID | Date | Décision | Motif | État |
|---|---|---|---|---|
| D-001 | 2026-12-04 | Jeu original en monde ouvert, troisième personne, PC Windows en première cible | Cadrer le départ | Actif |
| D-002 | 2026-12-04 | Solo au lancement ; multijoueur reporté après validation du solo | Protéger la faisabilité | Actif |
| D-003 | 2026-12-04 | Zone pilote : place de la République, extension vers le canal Saint-Martin | Maîtriser l'échelle | Actif |
| D-004 | 2026-12-04 | Monde préparé et déterministe | Garantir la continuité | Actif |
| D-005 | 2026-12-04 | Unreal Engine 5 envisagé, version exacte à confirmer | Prototype préalable | À confirmer |
| D-006 | 2026-12-04 | Budget initial cible 0 €, sans serveur payant obligatoire pour le solo | Contrainte économique | Actif |
| D-007 | 2026-12-04 | Dépôt documentaire uniquement, sans projet moteur factice | Éviter toute fausse déclaration | Actif |
| D-008 | 2026-12-04 | Le dépôt doit permettre une reprise par une autre IA sans dépendre de la conversation précédente ; la transmission est documentée et soumise aux mêmes règles de preuve que le reste du projet | Continuité, portabilité et indépendance vis-à-vis d'un assistant | Actif |
| D-009 | 2026-12-04 | Chaque fin de palier doit inclure un bilan factuel, plusieurs scénarios possibles pour la suite et une recommandation argumentée ; le propriétaire conserve la décision finale | Orienter le développement sans automatiser les choix stratégiques | Actif |
| D-010 | 2026-12-04 | Définition du snapshot de 1 km² centré sur la place de la République avec découpage en zones A, B et C | Cadrer l'emprise pilote et éviter la dérive de périmètre | Actif |
| D-011 | 2026-12-04 | Définition du carré de 1 000 × 1 000 mètres centré sur le centre physique du bassin au niveau du sol, orienté selon le nord géographique | Fixer l'ancrage géométrique et l'orientation cardinale | Actif |
| D-012 | 2026-12-04 | Emprise métrique officielle du snapshot pilote en RGF93 / Lambert-93 (EPSG:2154) : centre monument République (X=653335, Y=6863230), bornes X=[652835..653835], Y=[6862730..6863730] (carré de 1 000 m × 1 000 m) | Remplacée par D-013 (Option 2 / Variante B) | Remplacée |
| D-013 | 2026-12-04 | Carré pilote actif (Option 2 / Variante B) en EPSG:2154 : centre X=653 332 m, Y=6 863 241 m, bornes X=[652 832 ; 653 832], Y=[6 862 741 ; 6 863 741], emprise 1 000 m × 1 000 m (précision absolue non certifiée) | Remplace D-012 et fixe la référence active | Actif |

## Décision D-013 (Active — Option 2 / Variante B)

- **Identifiant / Date** : D-013 — 2026-12-04
- **Contexte** : Remplacement de D-012 (X=653335, Y=6863230), décalée d'environ 11,46 m (ΔX ≈ -2,73 m, ΔY ≈ +11,13 m) par rapport au centre du bassin circulaire relevé sur BD ORTHO® RVB (IGNF_BD-ORTHO) à la place de la République.
- **Choix** : **Option 2 / Variante B** validée (D-012 marquée Remplacée dans l'historique ; D-013 Active).
  - Centre actif : X = 653 332 m ; Y = 6 863 241 m
  - CRS : EPSG:2154 (RGF93 / Lambert-93)
  - Bornes X : [652 832 ; 653 832]
  - Bornes Y : [6 862 741 ; 6 863 741]
  - Emprise : 1 000 m x 1 000 m
- **Preuves et coordonnées brutes conservées** :
  - Source orthophotographique locale : BD ORTHO® RVB (IGNF_BD-ORTHO), couche Photographies aériennes sur Cartes.gouv.fr, prise de vue locale 27/08/2024, résolution native locale 20 cm (capture d'origine `cpaut.jpg` archivée dans le dépôt sous `Docs/WORLD/preuves/cpaut.png`, SHA-256 : `7e4a73b7f01c2dd6146c50218a08bb1efd4327267956e974b34dce7c1ca6f251`).
  - Centre ajusté du bassin (8 points, méthode de Kasa) : X = 653 332,27 m ; Y = 6 863 241,13 m (rayon 10,69 m, diamètre 21,39 m, écart-type empirique des résidus radiaux calculé avec n−1 au dénominateur ≈ 0,063 m).
  - Repère central / piédestal (centre.jpg) : X = 653 332,09 m ; Y = 6 863 240,05 m.
  - 8 points relevés sur le contour du bassin (EPSG:2154) :
    1. Gauche : X = 653 323,97 m ; Y = 6 863 248,01 m (gauche_2.jpg)
    2. Haut : X = 653 340,72 m ; Y = 6 863 247,67 m (haut_2.jpg)
    3. Bas : X = 653 324,67 m ; Y = 6 863 233,61 m (bas_2.jpg)
    4. Droite : X = 653 338,81 m ; Y = 6 863 232,54 m (droite_2.jpg)
    5. Haut-Droite : X = 653 342,81 m ; Y = 6 863 242,78 m (diagonale en haut a droite entre haut et droite.jpg)
    6. Bas-Droite : X = 653 332,96 m ; Y = 6 863 230,53 m (diagonale en bas a droite entre droite et bas .jpg)
    7. Bas-Gauche : X = 653 321,89 m ; Y = 6 863 238,67 m (diagonale en bas a gauche entre bas et gauche.jpg)
    8. Haut-Gauche : X = 653 331,70 m ; Y = 6 863 251,75 m (diagonale en haut a gauche entre gauche et haut.jpg)
- **Précautions et réserves** : ≈ 0,063 m reflète la cohérence interne du cercle ajusté, non la précision absolue du géoréférencement ; bassin retenu comme repère physique ; précision absolue du géoréférencement non certifiée.


- **Traçabilité et limites de la preuve BD ORTHO** : vue `cartes.gouv.fr` (Explorer), couche `Photographies aériennes` (rattachée à `BD ORTHO® RVB` / `IGNF_BD-ORTHO`, IGN ; opacité 100 %), prise de vue `27-08-2024` (année `2024`) et résolution `20 cm` relevées sur `cpaut.png` ; archive locale `Docs/WORLD/preuves/cpaut.png` (SHA-256 : `7e4a73b7f01c2dd6146c50218a08bb1efd4327267956e974b34dce7c1ca6f251`). Voir `Docs/WORLD/preuves/README_BD_ORTHO.md`. La résolution (`20 cm`), la cohérence interne du cercle (≈ 0,063 m) et la date ne certifient pas la précision planimétrique absolue du géoréférencement.

## Format d'une nouvelle décision
Identifiant, date, contexte, options, choix, conséquences, coûts, risques et critères de réexamen.
