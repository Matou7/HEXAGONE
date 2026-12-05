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
- **Restrictions / garde-fous projet :** `Phase 0` clôturée avec réserves (`I-003` ouverte) et `Phase 1` verrouillée / non démarrée ; aucun téléchargement de nuage de points `LAZ`/`COPC` ou dalle ni import Unreal Engine 5 ; budget cible `0 €`, aucun serveur payant requis pour le solo.

## 3. Densité, contenu 3D et qualification de la précision
- **Produits et classes ciblés :** nuage de points classifié (sol, bâti, végétation, sursol/infrastructures) et modèles altimétriques (MNT / MNS) sur le carré `1 000 m × 1 000 m`.
- **Densité et précision géométrique annoncées :** densité moyenne nationale d'au moins `10 points/m²` ; spécifications nationales visant une exactitude altimétrique de l'ordre de `<= 10 cm à 20 cm` et planimétrique de l'ordre de `<= 20 cm à 50 cm` (selon classe, relief et végétation).
- **Limites de qualification :** la précision absolue locale sur `D-013` nécessite une référence géodésique / points de contrôle indépendants ; les futurs recouvrements avec `BD ORTHO`, `BD TOPO` et `OSM` mesureront uniquement des écarts relatifs inter-couches.

## 4. Vérification locale sur D-013 (campagne, dalles, produits et état d'accès)
- **Emprise contrôlée :** `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]` (`EPSG:2154`, centre `X = 653 332 m`, `Y = 6 863 241 m`, Place de la République / Paris 75011).
- **Mode de consultation :** consultation non intrusive via visualiseur `cartes.gouv.fr`, fiche métadonnées XML `IGNF_MNT-LIDAR-HD` et carte de prévision au `03/12/2026` (`Phase 0`, sans téléchargement de dalles `LAZ`/`COPC` ni import Unreal Engine 5).
- **Règle de qualification :** distinguer strictement `MNS` (sursol), `MNT` (terrain nu) et nuage de points classifié ; aucune certification de précision absolue locale à ce stade.

| Composante / Produit LiDAR HD | État constaté sur D-013 / vue | Campagne, dalle & date relevées | Précision / qualité | Limites & non-confirmations |
|---|---|---|---|---|
| `MNS` (`Relief du sursol HD (MNS LiDAR HD)`) | Disponibilité visuelle confirmée sur la Place de la République / `D-013` | Campagne, identifiant de dalle `1 km x 1 km` et date de vol locale non affichés sur la capture | Observation préliminaire uniquement ; précision absolue non certifiée | Visibilité `MNS` ne vaut pas validation de toute la chaîne ni de la dalle exacte |
| `MNT` (`Relief du terrain HD (MNT LiDAR HD)` + fiche XML `IGNF_MNT-LIDAR-HD`) | Fiche XML `IGNF_MNT-LIDAR-HD` relevée + test au clic sur `cartes.gouv.fr` (`2026-12-05`, `info.jpg`) : couche raster d'ombrage non interrogeable (`Pas d'infos disponibles`) | Publication `2025-01-01`, révision `2026-09-30` / `2026-10-15`, période `2021-01-01`-`2026-01-01` ; dalle/campagne locale non exposées au clic | Spécifications fiche (grille `50 cm` / `5 m` à venir, `EPSG:2154`, restrictions `ZICAD`) ; aucune cote `Z` ni précision locale certifiées | Couche visualiseur non interrogeable en `Z` ni en métadonnées locales ; dalle et campagne exactes sur `D-013` non confirmables sans téléchargement |
| Nuage de points classifié (`LAZ` / `COPC`) | Mentionné dans la fiche `IGNF_MNT-LIDAR-HD` et la légende de la carte au `03/12/2026` | Date d'acquisition locale et dalle `1 km x 1 km` sur `D-013` non affichées | Densité `>= 10 pts/m2` issue du descriptif général ; densité réelle locale non mesurée | Disponibilité locale effective et qualité non confirmées sans inspection de la dalle ; aucun téléchargement |

- **Constat de clôture `Phase 0` sur `LiDAR HD` (`2026-12-05`) :** sous contrainte stricte `Phase 0` (consultation non intrusive sans téléchargement de dalles `LAZ`/`COPC`), ni le visualiseur `cartes.gouv.fr` (`MNT` en raster d'ombrage non interrogeable au clic, `info.jpg`) ni la fiche XML nationale `IGNF_MNT-LIDAR-HD` ne fournissent l'identifiant exact de dalle, la date de vol locale ni la preuve de disponibilité effective du nuage classifié sur `D-013`. Le statut `Vérifiée avec réserves` est donc maintenu explicitement comme risque documenté pour l'arbitrage de sortie de `Phase 0`.
