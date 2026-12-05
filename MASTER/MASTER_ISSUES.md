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
| BD ORTHO | Référence visuelle | Vérifiée avec réserves (cpaut.png archivé ; précision absolue non certifiée) | Preuve Docs/WORLD/preuves/cpaut.png et audit Docs/WORLD/preuves/AUDIT_BD_ORTHO.md (IGNF_BD-ORTHO / ORTHOIMAGERY.ORTHOPHOTOS, 27-08-2024, 20 cm, EPSG:2154, Licence Ouverte Etalab 2.0) ; précision absolue locale non certifiée |
| BD TOPO | Structure urbaine (bâtiments, routes, infrastructures) | Vérifiée avec réserves (dispo locale D-013) | Audit Docs/WORLD/preuves/AUDIT_BD_TOPO.md (Etalab 2.0, `BATIMENT0000000245187724`, `TRONROUT0000000338279029`) ; qualité en observation préliminaire, millésime global non affiché, précision absolue non certifiée |
| LiDAR HD | Relief, surfaces et hauteurs | Vérifiée avec réserves (dispo visuelle D-013) | Audit Docs/WORLD/preuves/AUDIT_LIDAR_HD.md (Etalab 2.0, `Relief du sursol HD (MNS LiDAR HD)` visible) ; campagne/dalle/millésime non affichés, qualité en observation préliminaire, précision absolue non certifiée |
| OSM | Complément urbain et objets manquants | Vérifiée avec réserves (dispo locale D-013) | Audit Docs/WORLD/preuves/AUDIT_OSM.md (ODbL 1.0, `node 338489577` reprojeté `X=653294.43 m / Y=6863227.57 m`, cyclable Magenta v16, `way 63645082` Bâtiment v8) ; tags relevés mais ID cyclable et coordonnées `way` à compléter, qualité en observation préliminaire, précision absolue non certifiée |

- **Source complémentaire éventuelle (RGE ALTI)** : à examiner uniquement comme complément altimétrique après le cycle principal BD ORTHO → BD TOPO → LiDAR HD → OSM ; la géodésie sert de contrôle transversal de l'ancrage et des référentiels.
