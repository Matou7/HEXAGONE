# Audit formel — BD ORTHO (Référence D-013)

- **Emprise active (D-013) :** centre `X = 653 332 m`, `Y = 6 863 241 m`, `EPSG:2154`, bornes `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, `1 000 m × 1 000 m`.
- **Preuve visuelle archivée :** `Docs/WORLD/preuves/cpaut.png` (SHA-256 : `7e4a73b7f01c2dd6146c50218a08bb1efd4327267956e974b34dce7c1ca6f251` ; portail `cartes.gouv.fr` Explorer ; couche `Photographies aériennes` ; prise de vue `27-08-2024` ; résolution affichée `20 cm`).
- **Statut de qualification :** Vérifiée avec réserves (identification officielle et licence documentées ; EMQ départementale Paris 75 et précision planimétrique absolue locale non certifiées).

## 1. Identification officielle et métadonnées
- **Producteur :** Institut national de l'information géographique et forestière (IGN).
- **Couche portail observée :** `Photographies aériennes` (flux WMTS Géoplateforme `ORTHOIMAGERY.ORTHOPHOTOS` sur `cartes.gouv.fr`).
- **Produit officiel rattaché :** `BD ORTHO®` Version 2.0 (`IGNF_BD-ORTHO` — fiche catalogue : `https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-ORTHO` ; documentation produit : `https://geoservices.ign.fr/bdortho` ; descriptif de contenu : `https://data.geopf.fr/annexes/ressources/documentation/DC_BDORTHO_2-0.pdf`).
- **Date de prise de vue relevée :** `27-08-2024` (année `2024`) sur `cpaut.png` (tableau officiel des dates de prise de vue : `https://data.geopf.fr/annexes/ressources/fiches/photographies-aeriennes-RVB/geoportail_dates_des_prises_de_vues_aeriennes-RVB.pdf`).
- **Couverture sur D-013 (Paris 75011) :** couverture nationale complète par département (Paris `75` inclus) ; bassin de la Place de la République vérifié visuellement sur `cpaut.png`.
- **CRS officiel du produit :** `EPSG:2154` (RGF93 / Lambert-93) pour les dalles livrables en France métropolitaine (`DC_BDORTHO_2-0.pdf`, section 3.6) ; diffusion WMTS web en `EPSG:3857`.

## 2. Licence et conditions d'utilisation
- **Licence applicable :** **Licence Ouverte / Open Licence version 2.0 (Etalab)** (applicable au jeu de données `IGNF_BD-ORTHO` / `BD ORTHO®` sur `cartes.gouv.fr` et `data.gouv.fr`).
- **Mention d'attribution requise :** citer explicitement le producteur et la date/millésime de la donnée, ex. : `Source : IGN — BD ORTHO® (prise de vue 27-08-2024), Licence Ouverte Etalab 2.0`.
- **Droits d'usage :** reproduction, adaptation, extraction et intégration autorisées (y compris pour un projet logiciel/jeu), sous réserve de mention de paternité et sans dénaturation de la source ou de la date.
- **Restrictions / points de vigilance :** aucune redevance ni serveur payant requis (conforme `D-006`) ; cadre projet actuel : `Phase 0` clôturée avec réserves (`I-003` ouverte), `Phase 1` verrouillée / non démarrée, aucun téléchargement massif ni import Unreal Engine 5 à ce stade.

## 3. Qualification de la précision
- **Résolution pixel relevée :** `20 cm` (taille nominale du pixel au sol ; distincte de la précision géométrique).
- **Cohérence interne cercle bassin (Kasa, 8 points, n-1) :** `~0,063 m` (dispersion interne de l'ajustement sur le bassin ; ne garantit pas la précision géographique absolue).
- **Précision géométrique annoncée (spécifications IGN) :** `DC_BDORTHO_2-0.pdf` (section 5.2) renvoie au fichier tabulé des erreurs moyennes quadratiques (EMQ) par département sur `geoservices.ign.fr` (objectif RGE/BD ORTHO au sol < `0,8 m` EMQ ; dévers maximal des objets en élévation observable jusqu'à `33 % – 38 %`).
- **Vérification archive `RCQ_BDORTHO.zip` (2026-12-05) :** l'archive `BD ORTHO® - Rapports de contrôle qualité` contient 20 rapports départementaux individuels (`RCQ_BDORTHO_Dxx.pdf`), mais **aucune entrée pour `75` / `Paris` / `D75`** n'y figure ; aucune valeur d'EMQ départementale pour Paris `75` n'est donc établie par ce fichier et aucun rapport d'un autre département ne lui est substitué.
- **Précision planimétrique absolue :** Non certifiée localement sur `D-013`. Une vérification absolue exige le relevé de l'EMQ officielle du département 75 et une confrontation à des points de contrôle indépendants de coordonnées connues (ex. repères géodésiques IGN) ; les futurs recouvrements avec `BD TOPO`, `LiDAR HD` et `OSM` mesureront uniquement des écarts relatifs inter-couches, sans certifier l'exactitude absolue.
