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
- **Mode de consultation :** interrogation ponctuelle via `Interroger les objets` sur `openstreetmap.org` autour du point rouge sur la Place de la République (`Phase 0`, sans extraction massive Overpass/PBF ni import Unreal Engine 5).
- **Règle ODbL 1.0 :** `© Les contributeurs d'OpenStreetMap` (`ODbL 1.0`) ; les tags et libellés OSM sont isolés des sources `IGN` (`Licence Ouverte Etalab 2.0`).

| Objet / Repère local sur D-013 | Type / Identifiant OSM (`node` / `way` / `relation`) | Tags / libellés relevés tels quels | Cohérence relative avec `BD TOPO` / `BD ORTHO` | Limites constatées |
|---|---|---|---|---|
| Route secondaire Rue du Temple | Non précisé (`node`/`way`/`relation` non détaillé dans la liste) | `Route secondaire Rue du Temple` (détail complet des tags `clé=valeur` non ouvert dans cette vue) | Cohérence relative avec la voirie `Rue du Temple` / `BD TOPO` (`TRONROUT0000000338279029`) | Précision contributive non garantie uniformément ; pas de certification absolue |
| Chemin piéton #313420225 | Identifiant `#313420225` (type exact non précisé dans la liste) | `Chemin piéton #313420225` (tags détaillés non ouverts dans cette vue) | Cohérence relative avec les cheminements de la Place de la République | Attributs détaillés non relevés ici ; écart relatif uniquement |
| Autres objets à proximité (ex. `Arbre #13071446988`, `Escalier #313420272`, `Quai ferroviaire #313420195`) | Identifiants `#13071446988`, `#313420272`, `#313420195` | Libellés tels quels dans le panneau `Objets à proximité` | Présence locale confirmée autour de la Place de la République | Éléments ponctuels ou souterrains/ferroviaires ; aucune certification absolue |
