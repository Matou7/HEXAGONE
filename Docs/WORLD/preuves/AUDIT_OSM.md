# Audit formel — OSM / OpenStreetMap (Référence D-013)

- **Emprise active (D-013) :** centre `X = 653 332 m`, `Y = 6 863 241 m`, `EPSG:2154`, bornes `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, `1 000 m × 1 000 m`.
- **Rôle prévu dans le socle :** complément sémantique urbain (cheminements piétons, cyclables, mobilier/repères autour de la Place de la République), subordonné aux référentiels IGN pour le socle géométrique.
- **Statut de qualification :** Vérifiée avec réserves (licence `ODbL 1.0`, reprojection `EPSG:4326` -> `EPSG:2154` et limites contributives documentées ; horodatage d'extraction locale sur `D-013`, complétude des tags et précision absolue locale non certifiés).

## 1. Identification et métadonnées
- **Producteur / source :** communauté contributive **OpenStreetMap** (`https://www.openstreetmap.org`).
- **Couverture et millésime sur D-013 (Paris 75011) :** couverture urbaine dense sur Paris `75011`, mais hétérogène selon les attributs/tags ; horodatage d'extraction et état local sur le carré `1 000 m × 1 000 m` à consigner sans téléchargement hors cadre.
- **CRS natif et CRS cible :** stockage natif en `EPSG:4326` (WGS84) ; reprojection contrôlée obligatoire vers `EPSG:2154` (RGF93 / Lambert-93) pour toute superposition avec `D-013`.

## 2. Licence et conditions d'utilisation
- **Licence applicable :** **ODbL 1.0** (*Open Database License* — `https://www.openstreetmap.org/copyright`).
- **Mention d'attribution requise :** `© Les contributeurs d'OpenStreetMap` (avec mention explicite de la licence et de la source).
- **Points de vigilance juridique et garde-fous projet :** la clause *Share-Alike* (partage à l'identique) de la licence `ODbL 1.0` s'applique aux bases de données dérivées selon les modalités d'intégration ; à isoler clairement des couches IGN (`Licence Ouverte Etalab 2.0`) et des éléments d'architecture du jeu. Conforme `D-006` (`0 €`, aucun serveur payant requis pour le solo) ; `Phase 0` ouverte, `Phase 1` non démarrée, aucun téléchargement ni import Unreal Engine 5.

## 3. Sémantique urbaine et qualification de la précision
- **Attributs / éléments ciblés :** voies piétonnes/cyclables, traversées, accès, équipements et repères locaux sur `D-013`.
- **Précision géométrique annoncée :** non garantie uniformément (donnée collaborative ; précision variable selon l'origine des tracés et la mise à jour locale).
- **Limites de qualification :** la précision absolue locale sur `D-013` nécessite une référence géodésique / points de contrôle indépendants ; les futurs recouvrements avec `BD ORTHO`, `BD TOPO` et `LiDAR HD` mesureront uniquement des écarts relatifs inter-couches.

## 4. Vérification locale sur D-013 (objets, tags ODbL et cohérence relative)
- **Emprise contrôlée :** `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]` (`EPSG:2154`, centre `X = 653 332 m`, `Y = 6 863 241 m`, Place de la République / Paris 75011).
- **Mode de consultation :** consultation ponctuelle non intrusive sur `openstreetmap.org` (`Phase 0`, sans extraction massive Overpass/PBF ni import Unreal Engine 5).
- **Règle ODbL 1.0 :** distinguer strictement les tags communautaires `OSM` des sources `IGN` (`Licence Ouverte Etalab 2.0`) afin d'éviter toute contamination de licence.

| Objet / Repère local sur D-013 | Type / Identifiant OSM (`node` / `way` / `relation`) | Tags relevés tels quels | Cohérence relative avec `BD TOPO` / `BD ORTHO` | Limites constatées |
|---|---|---|---|---|
| *Aucun objet encore consigné* | À relever | À relever | À vérifier | Disponibilité locale et qualité locale non encore évaluées sur `D-013` |
