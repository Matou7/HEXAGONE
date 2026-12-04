# Audit formel — BD ORTHO (Référence D-013)

- **Emprise active (D-013) :** centre `X = 653 332 m`, `Y = 6 863 241 m`, `EPSG:2154`, bornes `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, `1 000 m × 1 000 m`.
- **Preuve visuelle archivée :** `Docs/WORLD/preuves/cpaut.png` (SHA-256 : `7e4a73b7f01c2dd6146c50218a08bb1efd4327267956e974b34dce7c1ca6f251` ; portail `cartes.gouv.fr` Explorer ; couche `Photographies aériennes` ; prise de vue `27-08-2024` ; résolution affichée `20 cm`).
- **Statut de qualification :** Vérifiée avec réserves (preuve archivée ; fiche officielle, licence et précision planimétrique absolue à vérifier formellement).

## 1. Identification officielle et métadonnées
- **Couche / produit rattaché dans le socle :** couche `Photographies aériennes` observée sur `cartes.gouv.fr` (Explorer) ; rattachée dans `D-013` à `BD ORTHO® RVB` / `IGNF_BD-ORTHO` (IGN) — identifiant/millésime exact de fiche à vérifier sur la documentation officielle.
- **Date de prise de vue relevée :** `27-08-2024` (année `2024`) sur la capture `cpaut.png`.
- **Couverture sur D-013 (Paris 75011) :** bassin de la Place de la République visible sur la capture ; couverture complète du carré `1 000 m × 1 000 m` à vérifier sur la fiche / emprise officielle.
- **CRS cible du projet :** `EPSG:2154` (RGF93 / Lambert-93) ; correspondance exacte des métadonnées de flux/couche à vérifier sur la source officielle.

## 2. Licence et conditions d'utilisation
- **Licence applicable :** À vérifier formellement sur la fiche officielle IGN / conditions d'utilisation de `cartes.gouv.fr` (ne pas présumer sans vérification textuelle).
- **Mention d'attribution requise :** À vérifier formellement selon le régime de diffusion de la ressource IGN / `cartes.gouv.fr`.
- **Droits d'usage (consultation, dérivation, intégration) :** À vérifier formellement selon le texte officiel (cadre actuel : `Phase 0` ouverte, `Phase 1` non démarrée, aucun téléchargement ni import Unreal Engine 5).
- **Restrictions / points de vigilance :** À vérifier formellement sur la fiche produit / portail `cartes.gouv.fr` (budget cible `0 €`, aucun serveur payant requis pour le solo).
- **Référence de consultation :** À consigner avec l'URL/titre exact de la fiche officielle consultée.

## 3. Qualification de la précision
- **Résolution pixel relevée :** `20 cm` (taille nominale du pixel au sol affichée ; distincte de la précision géométrique).
- **Cohérence interne cercle bassin (Kasa, 8 points, n-1) :** `~0,063 m` (dispersion interne de l'ajustement sur le bassin ; ne garantit pas la précision géographique absolue).
- **Précision planimétrique absolue :** Non certifiée tant que la fiche technique officielle et les recouvrements `BD TOPO` / `LiDAR HD` / `OSM` ne sont pas contrôlés.
