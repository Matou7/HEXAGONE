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
- **Points de vigilance juridique et garde-fous projet :** la clause *Share-Alike* (partage à l'identique) de la licence `ODbL 1.0` s'applique aux bases de données dérivées selon les modalités d'intégration ; à isoler clairement des couches IGN (`Licence Ouverte Etalab 2.0`) et des éléments d'architecture du jeu. Conforme `D-006` (`0 €`, aucun serveur payant requis pour le solo) ; `Phase 0` clôturée avec réserves (`I-003` ouverte), `Phase 1` verrouillée / non démarrée, aucun téléchargement massif ni import Unreal Engine 5.

## 3. Sémantique urbaine et qualification de la précision
- **Attributs / éléments ciblés :** voies piétonnes/cyclables, traversées, accès, équipements et repères locaux sur `D-013`.
- **Précision géométrique annoncée :** non garantie uniformément (donnée collaborative ; précision variable selon l'origine des tracés et la mise à jour locale).
- **Limites de qualification :** la précision absolue locale sur `D-013` nécessite une référence géodésique / points de contrôle indépendants ; les futurs recouvrements avec `BD ORTHO`, `BD TOPO` et `LiDAR HD` mesureront uniquement des écarts relatifs inter-couches.

## 4. Vérification locale sur D-013 (objets, tags ODbL et cohérence relative)
- **Emprise contrôlée :** `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]` (`EPSG:2154`, centre `X = 653 332 m`, `Y = 6 863 241 m`, Place de la République / Paris 75011).
- **Mode de consultation :** interrogation ponctuelle sur `openstreetmap.org` (consultation effectuée durant `Phase 0`, puis reprise sous `I-003` ouverte avec `Phase 1` verrouillée / non démarrée : consultation de `node` / `way` et XML brut d'un nœud, sans extraction massive Overpass/PBF ni import Unreal Engine 5).
- **Règle ODbL 1.0 :** `© Les contributeurs d'OpenStreetMap` (`ODbL 1.0`) ; les tags, identifiants et libellés OSM sont isolés des sources `IGN` (`Licence Ouverte Etalab 2.0`).
- **Horodatage / état de relevé :** relevés consignés le `2026-12-05` (`timestamp` XML relevé sur le nœud : `2025-12-04T22:17:56Z` ; `version #16` et `version #8` relevées telles quelles sans date d'extraction affichée sur les captures de `way`).

| Objet / Repère local sur D-013 | Type / Identifiant OSM | Tags `clé=valeur` & coordonnées / position relevés tels quels | Cohérence relative avec `BD TOPO` / `BD ORTHO` | Limites constatées |
|---|---|---|---|---|
| Feu / signalisation `338489577` | `node` `338489577` (version `10`) | `highway=traffic_signals` ; WGS84 `lat=48.8673827`, `lon=2.3633179` -> Lambert-93 `X = 653 294,43 m`, `Y = 6 863 227,57 m` (`timestamp: 2025-12-04T22:17:56Z` ; relevé le `2026-12-05`) | À l'intérieur de `D-013` (~37,6 m à l'ouest et ~13,4 m au sud du centre `653 332 / 6 863 241`) | Précision contributive non certifiée ; reprojection vérifiée mais pas de certification de précision absolue |
| Aménagement cyclable `Boulevard de Magenta` | `way` (ID non lisible sur la capture, version `#16`) | `highway=cycleway`, `name=Boulevard de Magenta`, `surface=asphalt`, `smoothness=good`, `lit=yes`, `cycleway=sidewalk`, `colour=green`, `operator=Ville de Paris`, `enforcement:operator=Police nationale`, `operator:authority=Maire de Paris après avis du préfet de police`, `operator:authority:related_law=IV de l'article L. 2512-14 du code général des collectivités territoriales`, `operator:url=https://cdn.paris.fr/paris/2020/02/26/5bf469a311d0beb9911e92d113781550.ai`, `name:etymology:wikidata=Q681430`, `name:zh=马真塔大道` ; position visible surlignée au sud-ouest de la place | Cohérence visuelle relative avec la voirie du secteur | ID `way` non lisible sur la capture et coordonnées numériques non affichées dans le panneau ; écart relatif uniquement |
| Bâtiment `63645082` | `way` `63645082` (version `#8`, `20 nœuds`) | `building=apartments`, `building:levels=4`, `roof:levels=1`, `source=cadastre-dgi-fr source : Direction Générale des Impôts - Cadastre. Mise à jour : 2010`, `start_date=1861...1890` ; emprise surlignée à l'est entre `Rue de Malte` et `Avenue de la République` | Cohérence visuelle relative avec le tissu bâti autour de la Place de la République | Source cadastrale ancienne (mise à jour 2010) ; pas de certification de précision absolue |

- **Constat sur `OSM` (2026-12-05, `Phase 0` clôturée avec réserves / `I-003` ouverte) :** l'identifiant du `way` cyclable (`Boulevard de Magenta`, version `#16`) et les coordonnées numériques des deux `way` (`Boulevard de Magenta` et `Bâtiment 63645082`) ne sont pas visibles sur les captures ponctuelles ; aucune extraction massive (Overpass/PBF) n'est effectuée (`Phase 1` verrouillée / non démarrée). Ces éléments restent à compléter ou à accepter comme limite explicite sous `I-003`.
