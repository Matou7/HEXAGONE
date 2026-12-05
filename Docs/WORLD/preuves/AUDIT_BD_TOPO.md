# Audit formel — BD TOPO (Référence D-013)

- **Emprise active (D-013) :** centre `X = 653 332 m`, `Y = 6 863 241 m`, `EPSG:2154`, bornes `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, `1 000 m × 1 000 m`.
- **Rôle prévu dans le socle :** structure urbaine (bâtiments, routes, voirie, infrastructures) à qualifier avant tout téléchargement ou modélisation.
- **Statut de qualification :** Vérifiée avec réserves (identification officielle, modèle de données et Licence Ouverte Etalab v2.0 documentés ; preuve attributaire locale sur `D-013` consignée en Section 4 (2 objets relevés), mais millésime global non affiché et précision absolue locale non certifiés).

## 1. Identification officielle et métadonnées
- **Producteur :** Institut national de l'information géographique et forestière (IGN).
- **Produit / collection officiel :** `BD TOPO®` version 3.5 relevée sur la fiche `cartes.gouv.fr` (identifiant catalogue `IGNF_BD-TOPO` — documentation produit : `https://geoservices.ign.fr/bdtopo` ; catalogue : `https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO`).
- **Millésime / rythme d'édition :** fiche `cartes.gouv.fr` (consultée le 2026-12-05 via `bdtopofiche.png`) indiquant `Mis à jour il y a 24 jours • Mise à jour continue` en version 3.5 (avec `BD TOPO® Express` hebdomadaire depuis mai 2025 et `Différentiel BD TOPO®` entre éditions trimestrielles de 3 mois) ; millésime global unique absent du panneau couche web et attributs `date_modification` propres à chaque objet relevés en Section 4.
- **Couverture sur D-013 (1 000 m × 1 000 m) :** couverture nationale complète par département (Paris `75` inclus) selon les spécifications IGN ; vérification attributaire locale consignée en Section 4 sur `D-013` (`BATIMENT0000000245187724` et `TRONROUT0000000338279029`) ; millésime global unique non affiché dans le panneau couche.
- **CRS officiel :** `EPSG:2154` (RGF93 / Lambert-93) pour la planimétrie en France métropolitaine et `IGN69` (`EPSG:5720`) pour l'altimétrie (diffusion flux web WFS/WMS également disponible en `EPSG:3857` / `EPSG:4326`).

## 2. Licence et conditions d'utilisation
- **Licence applicable :** **Licence Ouverte / Open Licence version 2.0 (Etalab)** (applicable au jeu de données `IGNF_BD-TOPO` / `BD TOPO®`).
- **Mention d'attribution requise :** citer explicitement le producteur et l'édition/millésime, ex. : `Source : IGN — BD TOPO® (édition AAAA-MM), Licence Ouverte Etalab 2.0`.
- **Droits d'usage et garde-fous projet :** reproduction, extraction et intégration autorisées sans redevance ni serveur payant requis (conforme `D-006`) ; cadre actuel : `Phase 0` clôturée avec réserves (`I-003` ouverte), `Phase 1` verrouillée / non démarrée, aucun téléchargement massif ni import Unreal Engine 5.

## 3. Contenu urbain attendu et qualification de la précision
- **Thèmes / classes d'objets visés :** thème *Bâti* (`BATIMENT` : emprises au sol, `HAUTEUR`, `ALTITUDE_MIN_SOL`, `ALTITUDE_MIN_TOIT`, `NATURE`), thème *Transport* (`TRONCON_DE_ROUTE`, `EQUIPEMENT_DE_TRANSPORT`), thème *Zones d'activité ou d'intérêt* (`ZONE_D_ACTIVITE_OU_D_INTERET`) autour de la Place de la République.
- **Précision géométrique annoncée (spécifications IGN) :** classe métrique à pluri-métrique selon la source de levé (typiquement `~0,5 m à 1 m` pour les objets issus de levés récents / photogrammétrie / LiDAR, jusqu'à `~2,5 m` sur des objets anciens ; hauteurs de bâtiments dérivées avec une incertitude typique de `1 m à 2 m`).
- **Limites de qualification :** la précision absolue locale sur `D-013` reste non certifiée tant qu'une confrontation à des points de contrôle indépendants n'est pas réalisée ; les futurs recouvrements avec `BD ORTHO`, `LiDAR HD` et `OSM` mesureront uniquement des écarts relatifs inter-couches.

## 4. Vérification locale sur D-013 (disponibilité, attributs et calage relatif)
- **Emprise contrôlée :** `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]` (`EPSG:2154`, centre `X = 653 332 m`, `Y = 6 863 241 m`, Place de la République / Paris 75011 et abords `75103`).
- **Mode de consultation :** consultation ponctuelle des couches `BD TOPO® Bâtiment` et `BD TOPO® Réseau routier` sur `cartes.gouv.fr/explor` au-dessus des photographies aériennes (audit engagé en `Phase 0` et poursuivi sous `I-003` ouverte, `Phase 1` verrouillée / non démarrée, sans téléchargement massif ni import Unreal Engine 5).
- **Millésime / date relevée localement :** pas de millésime global unique affiché dans le panneau couche ; dates d'objets relevées telles quelles (date_modification: Feb 28, 2019 sur le bâtiment ; date_modification: Dec 14, 2024 sur le tronçon de route).
- **Alignement visuel relatif avec `BD ORTHO` (27-08-2024, 20 cm) :** correspondance visuelle générale avec le tissu bâti et la voirie autour de la Place de la République (mesure un écart relatif inter-couches, sans certifier la précision absolue).

| Objet / Repère local sur D-013 | Classe / Thème | Attributs relevés tels quels | Cohérence visuelle avec `BD ORTHO` | Limites constatées |
|---|---|---|---|---|
| `BATIMENT0000000245187724` | `BD TOPO® Bâtiment` | `nature: Indifférenciée`, `usage_1: Résidentiel`, `usage_2: Commercial et services`, `hauteur: 22.7`, `altitude_minimale_sol: 35.0`, `altitude_minimale_toit: 57.7`, `methode_d_acquisition_planimetrique: BDParcellaire recalée`, `methode_d_acquisition_altimetrique: Interpolation bâti BDTopo`, `precision_planimetrique: 3.0`, `precision_altimetrique: 2.5`, `date_modification: Feb 28, 2019`, `identifiants_rnb: AGAXWM8BTR8P` | Cohérence visuelle relative globale ; écart altimétrique interne cohérent (57,7 - 35,0 = 22,7 m) | Cohérence interne uniquement ; `precision_planimetrique: 3.0` m ; pas de certification absolue |
| `TRONROUT0000000338279029` | `BD TOPO® Réseau routier` | `nature: Route à 2 chaussées`, `nom_voie_ban_gauche`/`droite: Rue du Temple` (`R DU TEMPLE`), `insee_commune: 75103`, `largeur_de_chaussee: 5.0`, `methode_d_acquisition_planimetrique: Calculé`, `methode_d_acquisition_altimetrique: BDTopo`, `precision_planimetrique: 20.0`, `precision_altimetrique: 1.5`, `date_modification: Dec 14, 2024` | Cohérence visuelle relative globale avec la voirie du secteur | `precision_planimetrique: 20.0` m (méthode `Calculé`) : à ne pas traiter comme référence métrique fine ; pas de certification absolue |
