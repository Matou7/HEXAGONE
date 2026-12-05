# Audit formel — BD TOPO (Référence D-013)

- **Emprise active (D-013) :** centre `X = 653 332 m`, `Y = 6 863 241 m`, `EPSG:2154`, bornes `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, `1 000 m × 1 000 m`.
- **Rôle prévu dans le socle :** structure urbaine (bâtiments, routes, voirie, infrastructures) à qualifier avant tout téléchargement ou modélisation.
- **Statut de qualification :** Vérifiée avec réserves (identification officielle, modèle de données et Licence Ouverte Etalab v2.0 documentés ; millésime local Paris 75, preuve visuelle/attributaire sur `D-013` et précision absolue locale non certifiés).

## 1. Identification officielle et métadonnées
- **Producteur :** Institut national de l'information géographique et forestière (IGN).
- **Produit / collection officiel :** `BD TOPO®` Version 3.x (identifiant catalogue `IGNF_BD-TOPO` — documentation produit : `https://geoservices.ign.fr/bdtopo` ; catalogue : `https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO`).
- **Millésime / rythme d'édition :** publication trimestrielle officielle IGN (mars, juin, septembre, décembre) ; millésime exact et attributs `DATE_APPARITION` / `DATE_MODIFICATION` sur Paris `75` / `D-013` à relever lors du contrôle local.
- **Couverture sur D-013 (1 000 m × 1 000 m) :** couverture nationale complète par département (Paris `75` inclus) selon les spécifications IGN ; vérification visuelle/attributaire locale sur le carré `D-013` encore à archiver.
- **CRS officiel :** `EPSG:2154` (RGF93 / Lambert-93) pour la planimétrie en France métropolitaine et `IGN69` (`EPSG:5720`) pour l'altimétrie (diffusion flux web WFS/WMS également disponible en `EPSG:3857` / `EPSG:4326`).

## 2. Licence et conditions d'utilisation
- **Licence applicable :** **Licence Ouverte / Open Licence version 2.0 (Etalab)** (applicable au jeu de données `IGNF_BD-TOPO` / `BD TOPO®`).
- **Mention d'attribution requise :** citer explicitement le producteur et l'édition/millésime, ex. : `Source : IGN — BD TOPO® (édition AAAA-MM), Licence Ouverte Etalab 2.0`.
- **Droits d'usage et garde-fous projet :** reproduction, extraction et intégration autorisées sans redevance ni serveur payant requis (conforme `D-006`) ; cadre actuel : `Phase 0` ouverte, `Phase 1` non démarrée, aucun téléchargement ni import Unreal Engine 5.

## 3. Contenu urbain attendu et qualification de la précision
- **Thèmes / classes d'objets visés :** thème *Bâti* (`BATIMENT` : emprises au sol, `HAUTEUR`, `ALTITUDE_MIN_SOL`, `ALTITUDE_MIN_TOIT`, `NATURE`), thème *Transport* (`TRONCON_DE_ROUTE`, `EQUIPEMENT_DE_TRANSPORT`), thème *Zones d'activité ou d'intérêt* (`ZONE_D_ACTIVITE_OU_D_INTERET`) autour de la Place de la République.
- **Précision géométrique annoncée (spécifications IGN) :** classe métrique à pluri-métrique selon la source de levé (typiquement `~0,5 m à 1 m` pour les objets issus de levés récents / photogrammétrie / LiDAR, jusqu'à `~2,5 m` sur des objets anciens ; hauteurs de bâtiments dérivées avec une incertitude typique de `1 m à 2 m`).
- **Limites de qualification :** la précision absolue locale sur `D-013` reste non certifiée tant qu'une confrontation à des points de contrôle indépendants n'est pas réalisée ; les futurs recouvrements avec `BD ORTHO`, `LiDAR HD` et `OSM` mesureront uniquement des écarts relatifs inter-couches.

## 4. Vérification locale sur D-013 (disponibilité, attributs et calage relatif)
- **Emprise contrôlée :** `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]` (`EPSG:2154`, centre `X = 653 332 m`, `Y = 6 863 241 m`, Place de la République / Paris 75011).
- **Mode de consultation :** consultation ponctuelle de couche et d'info-bulles sur `cartes.gouv.fr/explor` (`Phase 0`, sans téléchargement massif ni import Unreal Engine 5).
- **Millésime / date de couche relevée localement :** à renseigner depuis les métadonnées de couche ou les attributs d'objets consultés.
- **Alignement visuel relatif avec `BD ORTHO` (`27-08-2024`, `20 cm`) :** à consigner (alignement général des toitures/emprises et axes de voirie ; mesure uniquement un écart relatif inter-couches, non une précision absolue).

| Objet / Repère local sur D-013 | Classe / Thème (`BATIMENT`, `TRONCON_DE_ROUTE`, etc.) | Attributs relevés (`HAUTEUR`, altitudes, dates) | Cohérence visuelle avec `BD ORTHO` | Limites constatées |
|---|---|---|---|---|
| *Aucun objet encore consigné* | À relever | À relever | À vérifier | Disponibilité locale et qualité locale non encore évaluées sur `D-013` |
