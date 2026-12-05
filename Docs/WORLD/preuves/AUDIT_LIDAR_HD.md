# Audit formel — LiDAR HD (Référence D-013)

- **Emprise active (D-013) :** centre `X = 653 332 m`, `Y = 6 863 241 m`, `EPSG:2154`, bornes `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, `1 000 m × 1 000 m`.
- **Rôle prévu dans le socle :** altimétrie fine, nuage de points 3D classifié, MNT / MNS et calibrage des hauteurs urbaines avant tout téléchargement ou modélisation.
- **Statut de qualification :** Vérifiée avec réserves (spécifications nationales, CRS et Licence Ouverte Etalab v2.0 documentés ; visibilité locale du produit `Relief du sursol HD (MNS LiDAR HD)` consignée en Section 4, mais campagne/dalle/millésime/nuage de points/densité et précision absolue locale non certifiés).

## 1. Identification officielle et métadonnées
- **Producteur :** Institut national de l'information géographique et forestière (IGN).
- **Programme / produit officiel :** programme national `LiDAR HD` (documentation produit : `https://geoservices.ign.fr/lidarhd` ; diffusion / consultation sur `cartes.gouv.fr`), structuré en dalles de `1 km × 1 km` (formats `LAZ` / `COPC` et produits dérivés MNT / MNS).
- **Campagne / millésime / état de publication sur Paris 75 (D-013) :** date/campagne de vol exacte et disponibilité publiée sur Paris `75` / carré `D-013` à vérifier sur la carte d'avancement et le catalogue IGN sans téléchargement de fichier lourd.
- **CRS officiel :** `EPSG:2154` (RGF93 / Lambert-93) pour la planimétrie et `IGN69` (`EPSG:5720`) pour l'altimétrie.

## 2. Licence et conditions d'utilisation
- **Licence applicable :** **Licence Ouverte / Open Licence version 2.0 (Etalab)** (réutilisation libre, y compris commerciale, sous réserve de mention de paternité).
- **Mention d'attribution requise :** citer explicitement le producteur et la campagne/ressource, ex. : `Source : IGN — LiDAR HD (campagne à préciser), Licence Ouverte Etalab 2.0`.
- **Restrictions / garde-fous projet :** aucun téléchargement de nuage de points ou dalle ni import Unreal Engine 5 en `Phase 0` ; budget cible `0 €`, aucun serveur payant requis pour le solo.

## 3. Densité, contenu 3D et qualification de la précision
- **Produits et classes ciblés :** nuage de points classifié (sol, bâti, végétation, sursol/infrastructures) et modèles altimétriques (MNT / MNS) sur le carré `1 000 m × 1 000 m`.
- **Densité et précision géométrique annoncées :** densité moyenne nationale d'au moins `10 points/m²` ; spécifications nationales visant une exactitude altimétrique de l'ordre de `<= 10 cm à 20 cm` et planimétrique de l'ordre de `<= 20 cm à 50 cm` (selon classe, relief et végétation).
- **Limites de qualification :** la précision absolue locale sur `D-013` nécessite une référence géodésique / points de contrôle indépendants ; les futurs recouvrements avec `BD ORTHO`, `BD TOPO` et `OSM` mesureront uniquement des écarts relatifs inter-couches.

## 4. Vérification locale sur D-013 (campagne, dalle et métadonnées)
- **Emprise contrôlée :** `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]` (`EPSG:2154` / `IGN69`, centre `X = 653 332 m`, `Y = 6 863 241 m`, Place de la République / Paris 75011).
- **Mode de consultation :** consultation visuelle non intrusive sur `cartes.gouv.fr/explor` avec la couche `Relief du sursol HD (MNS LiDAR HD)` active au-dessus de `Relief du terrain HD (MNT LiDAR HD)`, `BD TOPO` et `Photographies aériennes` (`Phase 0`, sans téléchargement de dalles LAZ/COPC ni import Unreal Engine 5).

| Élément contrôlé sur D-013 | Valeur relevée telle quelle | Source / Vue consultée | Limites constatées |
|---|---|---|---|
| Campagne / bloc `LiDAR HD` Paris 75 | Non affiché dans la vue couche | `cartes.gouv.fr/explor` (catalogue / pile des couches) | Nom de campagne/bloc IGN non confirmé sur cette vue |
| Dalle(s) couvrant `D-013` (`1 000 m × 1 000 m`) | Rendu `MNS LiDAR HD` visible sur Place de la République / `D-013` | `cartes.gouv.fr/explor` (rendu cartographique) | Couverture visuelle confirmée ; identifiant de dalle `1 km × 1 km` non affiché ici |
| Millésime d'acquisition / publication | Non affiché dans la vue couche | `cartes.gouv.fr/explor` | Date exacte d'acquisition/publication non confirmée |
| CRS horizontal / vertical & métadonnées | Produit `Relief du sursol HD (MNS LiDAR HD)` présent (`EPSG:2154` / `IGN69` attendu selon spécifications) | `cartes.gouv.fr/explor` + spécifications `AUDIT_LIDAR_HD.md` | Densité réelle locale et précision absolue non certifiées |
| Cohérence visuelle relative avec `BD TOPO` / `BD ORTHO` | Volumes bâtis et alignements urbains lisibles sur la Place de la République | `cartes.gouv.fr/explor` | Observation visuelle relative uniquement ; ne certifie pas la précision absolue |
