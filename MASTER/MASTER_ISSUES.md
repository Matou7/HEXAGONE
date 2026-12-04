# MASTER_ISSUES — Risques et inconnues

| ID | Sujet | Risque | Action | État |
|---|---|---|---|---|
| I-001 | Version Unreal | Évolution des outils/compatibilité | Comparer versions et tester sur machine cible | Ouvert |
| I-002 | Taille de zone | Dérive du périmètre | Polygone pilote de 1 km² fixé en RGF93 / Lambert-93 (EPSG:2154) autour du bassin circulaire du monument de la République (D-010, D-011, D-013 active ; D-012 remplacée) | Résolu sur définition géométrique et documentaire ; précision absolue du géoréférencement non certifiée |
| I-003 | Données géographiques | Licence, qualité, précision | Inventorier sources et obligations | Ouvert |
| I-004 | Densité urbaine | Coût CPU/GPU/mémoire | Prototyper une rue et mesurer | Ouvert |
| I-005 | PNJ/circulation | Simulation coûteuse ou artificielle | Définir niveaux de simulation | Ouvert |
| I-006 | Streaming | Pop-in, frontières incohérentes, pics mémoire | Tester transitions et voisinage | Ouvert |
| I-007 | Persistance | Perte ou duplication d'état | Définir identifiants et migrations | Ouvert |
| I-008 | Sauvegarde | Corruption ou régression | Définir format versionné et tests | Ouvert |
| I-009 | Performances | 8 Go VRAM et 16 Go RAM potentiellement limitants | Mesurer tôt et ajuster la portée | Ouvert |
| I-010 | Coût de production | Volume d'actifs sous-estimé | Construire une tranche verticale | Ouvert |

Aucun risque n'est clos sans preuve de résolution ou acceptation explicite.

## Cadre d'audit I-003 (carré D-013 : X = [652 832 ; 653 832], Y = [6 862 741 ; 6 863 741], EPSG:2154)

Ordre d'examen obligatoire : **BD ORTHO** -> **BD TOPO** -> **LiDAR HD** -> **OSM**. Chaque source doit être qualifiée selon sa licence, sa date, sa couverture, sa précision, son CRS et sa disponibilité réelle sur le carré pilote, vers l'un des états : VÉRIFIÉE, VÉRIFIÉE AVEC RÉSERVES ou REJETÉE (aucun téléchargement ni modification de données lors de cet audit).

| Source | Rôle prévu | Statut actuel | Critères à vérifier sur D-013 |
|---|---|---|---|
| BD ORTHO | Référence visuelle | Vérifiée avec réserves (cpaut.png archivé ; précision absolue non certifiée) | Preuve Docs/WORLD/preuves/cpaut.png (SHA-256 7e4a73b7f01c2dd6146c50218a08bb1efd4327267956e974b34dce7c1ca6f251), couche Photographies aériennes (cartes.gouv.fr, 27-08-2024, 20 cm) ; licence IGN/Cartes.gouv.fr à vérifier ; précision absolue non certifiée |
| BD TOPO | Structure urbaine (bâtiments, routes, infrastructures) | Non vérifiée | Licence, millésime/date, couverture EPSG:2154, précision, disponibilité réelle |
| LiDAR HD | Relief, surfaces et hauteurs | Non vérifiée | Licence, date d'acquisition, couverture dalles 1 km², densité/classification, CRS EPSG:2154, disponibilité réelle |
| OSM | Complément urbain et objets manquants | Non vérifiée | Licence ODbL / attribution, date d'extraction, couverture, précision relative, disponibilité réelle |

- **Source complémentaire éventuelle (RGE ALTI)** : à examiner uniquement comme complément altimétrique après le cycle principal BD ORTHO → BD TOPO → LiDAR HD → OSM ; la géodésie sert de contrôle transversal de l'ancrage et des référentiels.
