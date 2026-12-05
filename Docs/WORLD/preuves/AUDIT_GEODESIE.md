# Audit transversal — Géodésie et points de contrôle indépendants (Référence D-013)

- **Emprise active (D-013) :** centre `X = 653 332 m`, `Y = 6 863 241 m`, `EPSG:2154`, bornes `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, `1 000 m × 1 000 m` (Paris 75011 / Place de la République).
- **Rôle transversal :** évaluer un ancrage absolu indépendant (distinct des écarts relatifs entre `BD ORTHO`, `BD TOPO`, `LiDAR HD` et `OSM` qui peuvent partager un même décalage).
- **Statut de qualification :** Non vérifiée (contrôle du `2026-12-05` : `Géodésie (réseau de détail)` a retourné des métriques techniques JVM/Prometheus/Tomcat/GeoServer brutes au lieu d'une fiche de repère exploitable ; aucun repère géodésique ou de nivellement local relevé ni validé sur `D-013` ; précision absolue locale non certifiée).

## 1. Niveaux de preuve exiges
- **1. Produit national documenté :** spécifications officielles, systèmes de référence (`EPSG:2154` / `IGN69`) et licences décrits.
- **2. Disponibilité locale confirmée :** identification de repères / points d'appui pertinents autour de `D-013`, accessibilité et présence physique éventuelle constatées.
- **3. Qualité locale évaluée :** précision du repère jugée suffisante pour contrôler l'orthophoto / socle, méthode de comparaison indépendante consignée et limites explicitées sans prétendre à une certification si les conditions ne sont pas réunies.

## 2. Protocole d'audit géodésique sur D-013
- **Étape 1 — Identification :** repérer les repères géodésiques / nivellement IGN pertinents à proximité de `D-013` (sans téléchargement massif ni import Unreal Engine 5).
- **Étape 2 — Référentiel et qualité :** vérifier coordonnées, CRS (`EPSG:2154` / `IGN69`) et classe/précision officielle de chaque repère.
- **Étape 3 — Accessibilité et présence :** évaluer l'accessibilité et l'état/présence physique éventuelle sur le terrain.
- **Étape 4 — Adéquation au contrôle :** vérifier si la précision du point de contrôle est compatible avec le contrôle de `BD ORTHO` (`20 cm`) et du socle.
- **Étape 5 — Méthode et limites :** définir la méthode de comparaison indépendante et consigner les écarts ainsi que les limites (aucune certification absolue si les critères de précision ou de preuve ne sont pas réunis).

## 3. Relevé des repères IGN consultés autour de D-013
- **Emprise de recherche :** `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]` (`EPSG:2154` / `IGN69`) et abords immédiats de la Place de la République (Paris 75011).
- **Constat d'accès (`2026-12-05`) :** consultation non intrusive sur `cartes.gouv.fr` ; `Géodésie (réseau de détail)` a produit un flux brut de métriques JVM/JMX/Catalina/GeoServer sans fiche de repère exploitable, et `Géodésie (réseau de base)` a été observée dépliée sur une vue monde (`basegéo.jpg`) sans repère local identifié sur `D-013` ; aucun repère local n'a pu être relevé ni validé à ce stade (`Phase 0`, sans téléchargement massif ni import Unreal Engine 5).

| Identifiant / Matricule | Type (Planimétrie XY / Nivellement Z) | Coordonnées & CRS (`EPSG:2154` / `IGN69`) | Précision officielle | État fiche & visibilité `cpaut.png` | Exploitabilité et limites |
|---|---|---|---|---|---|
| *Aucun repère relevé* | Non déterminé | Non déterminé | Non déterminé | Retour anomalie JVM/GeoServer sur `Géodésie (réseau de détail)` et vue monde `basegéo.jpg` sur `Géodésie (réseau de base)` le `2026-12-05` ; non vérifié sur `cpaut.png` | Non exploitable à ce stade ; aucun repère inventé ; aucune certification de précision absolue locale sur `D-013` |
