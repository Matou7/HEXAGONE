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
| D-010 | 2026-12-04 | Principe de snapshot géographique de 1 km² (1 000 m × 1 000 m) centré sur la place de la République avec greybox progressif : Zone A (cœur : place, monument, esplanade, façades immédiates), Zone B (périphérie simplifiée), Zone C (canal Saint-Martin, exclu de la première construction) | Éviter la dérive de production et disposer d'un périmètre de mesure fixe ; orientation et 4 limites exactes encore à arrêter | Actif |
| D-011 | 2026-12-04 | Ancrage géométrique du snapshot pilote : carré de 1 000 m × 1 000 m centré sur le monument de la place de la République, aligné sur le nord géographique (axes cardinaux stricts) | Simplifier la projection cartographique, les coordonnées spatiales et l'intégration des données | Actif |
| D-012 | 2026-12-04 | Emprise métrique officielle du snapshot pilote en RGF93 / Lambert-93 (EPSG:2154) : centre monument République (X=653335, Y=6863230), bornes X=[652835..653835], Y=[6862730..6863730] (carré de 1 000 m × 1 000 m) | Assurer une référence métrique cohérente pour l'intégration des données géographiques dans Unreal Engine (correspondance exacte du centre avec le monument et des sources/licences à vérifier dans I-003) | Remplacée |

## Décision D-013 (Active — Option 2 / Variante B)

- **Identifiant / Date** : D-013 — 2026-12-04
- **Contexte** : Remplacement de D-012 (X=653335, Y=6863230), décalée d'environ 11,46 m (ΔX ≈ -2,73 m, ΔY ≈ +11,13 m) par rapport au centre du bassin circulaire relevé sur l'orthophotographie BD ORTHO® RVB (IGNF_BD-ORTHO) de la place de la République.
- **Options examinées** :
  - Option 1 : Conserver l'ancien centre 653 335 / 6 863 230 et enregistrer le bassin séparément.
  - Option 2 / Variante A : Recentrer sur le calcul circulaire exact (653 332,27 / 6 863 241,13).
  - Option 2 / Variante B : Recentrer sur les coordonnées arrondies au mètre (653 332 / 6 863 241), cohérentes avec D-011 et conservant une emprise de 1 000 m x 1 000 m.
- **Choix** : **Option 2 / Variante B** validée (D-012 marquée Remplacée dans l'historique ; D-013 Active).
  - Centre actif : X = 653 332 m ; Y = 6 863 241 m
  - CRS : EPSG:2154 (RGF93 / Lambert-93)
  - Bornes X : [652 832 ; 653 832]
  - Bornes Y : [6 862 741 ; 6 863 741]
  - Emprise : 1 000 m x 1 000 m
- **Preuves et coordonnées brutes conservées** :
  - Source orthophotographique locale : BD ORTHO® RVB (IGNF_BD-ORTHO), couche Photographies aériennes sur Cartes.gouv.fr, prise de vue locale confirmée au 27/08/2024 (dans la fenêtre d'acquisition août 2024 sur Paris 75), résolution native locale 20 cm (cpaut.jpg).
  - Centre ajusté du bassin (8 points, méthode de Kasa) : X = 653 332,27 m ; Y = 6 863 241,13 m (rayon 10,69 m, diamètre 21,39 m, écart-type empirique des résidus radiaux (calculé avec n−1 au dénominateur) ≈ 0,063 m).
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
- **Précautions et réserves** :
  - L'écart-type de ≈ 0,063 m mesure uniquement la cohérence interne de l'ajustement circulaire aux 8 points, pas la précision planimétrique absolue du géoréférencement ou du pointage manuel.
  - La différence entre le centre du bassin et le point relevé sur le piédestal est notée sans affirmer une parallaxe démontrée sans analyse complémentaire ; le bassin circulaire au sol reste le repère physique retenu.
  - Précision absolue du géoréférencement non certifiée (réserve maintenue).

## Format d'une nouvelle décision
Identifiant, date, contexte, options, choix, conséquences, coûts, risques et critères de réexamen.
- **Tracabilite BD ORTHO (27/08/2024, 20 cm)** : couche Photographies aeriennes (BD ORTHO RVB / IGNF_BD-ORTHO) interrogee sur Cartes.gouv.fr ; capture locale cpaut.jpg mentionnee dans les echanges mais non encore versionnee dans l'arborescence du depot (preuve locale a archiver si besoin d'autonomie hors conversation).
- **Traçabilité BD ORTHO (27/08/2024, 20 cm)** : couche Photographies aériennes (BD ORTHO® RVB / IGNF_BD-ORTHO) interrogée sur Cartes.gouv.fr ; preuve locale cpaut.jpg citée lors de la vérification mais non encore versionnée dans le dépôt (à archiver si autonomie requise hors session).
