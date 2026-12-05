# MASTER_ISSUES — Risques et inconnues

| ID | Sujet | Risque | Action | État |
|---|---|---|---|---|
| I-001 | Version Unreal | Évolution des outils/compatibilité | Évaluer les versions candidates selon 6 axes (compatibilité matérielle, RAM/VRAM sans transformer une reco 32 Go en obligation ni préjuger avant mesure, stabilité, coût 0 €, flux solo, portabilité Windows) et 3 niveaux d'arbitrage (éligibilité documentaire, adéquation théorique, validation pratique différée à l'ouverture de Phase 1 ; protocole `P1-01` à `P1-07` dans `Tests/README.md`, non exécuté) | Ouvert (aucune version sélectionnée ; Phase 1 verrouillée) |
| I-002 | Taille de zone | Dérive du périmètre | Polygone pilote de 1 km² fixé en RGF93 / Lambert-93 (EPSG:2154) autour du bassin circulaire du monument de la République (D-010, D-011, D-013 active ; D-012 remplacée) | Résolu sur définition géométrique et documentaire ; précision absolue du géoréférencement non certifiée |
| I-003 | Données géographiques | Licence, qualité, précision | Inventorier sources et obligations | Ouvert |
| I-004 | Densité urbaine | Coût CPU/GPU/mémoire | Prototyper une rue et mesurer | Ouvert |
| I-005 | PNJ/circulation | Simulation coûteuse ou artificielle | Définir niveaux de simulation | Ouvert |
| I-006 | Streaming | Pop-in, frontières incohérentes, pics mémoire | Tester transitions et voisinage | Ouvert |
| I-007 | Persistance | Perte ou duplication d'état | Définir identifiants et migrations | Ouvert |
| I-008 | Sauvegarde | Corruption ou régression | Définir format versionné et tests | Ouvert |
| I-009 | Performances | 8 Go VRAM et 16 Go RAM (1×16 Go @ 2133 MT/s) limitants ; portabilité sur d'autres PC Windows | Conserver config de référence sans achat/XMP, concevoir portable multi-PC Windows (chemins relatifs, scalabilité) et mesurer tôt (`Tests/README.md`, campagnes `P1-01` à `P1-07` non exécutées) | Ouvert (diagnostic matériel enregistré le 2026-12-05 ; seuils à valider sur scène grise Phase 1) |
| I-010 | Coût de production | Volume d'actifs sous-estimé | Construire une tranche verticale | Ouvert |

Aucun risque n'est clos sans preuve de résolution ou acceptation explicite.

## Cadre d'audit I-003 (carré D-013 : X = [652 832 ; 653 832], Y = [6 862 741 ; 6 863 741], EPSG:2154)

Ordre d'examen obligatoire : **BD ORTHO** -> **BD TOPO** -> **LiDAR HD** -> **OSM**. Chaque source doit être qualifiée selon sa licence, sa date, sa couverture, sa précision, son CRS et sa disponibilité réelle sur le carré pilote, vers l'un des états : VÉRIFIÉE, VÉRIFIÉE AVEC RÉSERVES ou REJETÉE (aucun téléchargement ni modification de données lors de cet audit).

| Source | Rôle prévu | Statut actuel | Critères à vérifier sur D-013 |
|---|---|---|---|
| BD ORTHO | Référence visuelle | Vérifiée avec réserves (cpaut.png archivé ; précision absolue non certifiée) | Preuve Docs/WORLD/preuves/cpaut.png et audit Docs/WORLD/preuves/AUDIT_BD_ORTHO.md (IGNF_BD-ORTHO / ORTHOIMAGERY.ORTHOPHOTOS, 27-08-2024, 20 cm, EPSG:2154, Licence Ouverte Etalab 2.0) ; précision absolue locale non certifiée |
| BD TOPO | Structure urbaine (bâtiments, routes, infrastructures) | Vérifiée avec réserves (dispo locale D-013) | Audit Docs/WORLD/preuves/AUDIT_BD_TOPO.md (Etalab 2.0, `BATIMENT0000000245187724`, `TRONROUT0000000338279029`) ; qualité en observation préliminaire, millésime global non affiché, précision absolue non certifiée |
| LiDAR HD | Relief, surfaces et hauteurs | Vérifiée avec réserves (D-013) | Audit Docs/WORLD/preuves/AUDIT_LIDAR_HD.md (Etalab 2.0, `MNS` visible, fiche XML `IGNF_MNT-LIDAR-HD`, carte `03/12/2026`) ; campagne/dalle/millésime locaux, disponibilité effective sur D-013, nuage classifié vérifié et précision absolue non certifiés |
| OSM | Complément urbain et objets manquants | Vérifiée avec réserves (D-013) | Audit Docs/WORLD/preuves/AUDIT_OSM.md (ODbL 1.0, `node 338489577` reprojeté `X=653294.43 m / Y=6863227.57 m`, cyclable Magenta v16, `way 63645082` Bâtiment v8) ; ID cyclable et coordonnées des `way` à compléter, précision absolue non certifiée |

| Géodésie (contrôle transversal) | Ancrage absolu indépendant (`EPSG:2154` / `IGN69`) | Vérifiée avec réserves (2026-12-05) | Audit Docs/WORLD/preuves/AUDIT_GEODESIE.md ; anomalies/`429` `cartes.gouv.fr` + 8 repères nivellement `EN SERVICE` (`2011`) Place de la République sur `D-013` (Paris Data ODbL, `ALTITUDE_NVP`/`ALTITUDE_IGN69` séparés, reprojetés `EPSG:2154`) ; précision planimétrique `XY` cartographique non certifiée et rattachement géodésique IGN complet non établi |

- **Source complémentaire éventuelle (RGE ALTI)** : à examiner uniquement comme complément altimétrique après le cycle principal BD ORTHO → BD TOPO → LiDAR HD → OSM ; la géodésie sert de contrôle transversal de l'ancrage et des référentiels.

### Sous-risques consolidés de I-003 (synthèse `Docs/WORLD/preuves/SYNTHESE_I003_D013.md`)

| Sous-risque I-003 | État actuel | Portée / limite documentaire |
|---|---|---|
| Licences et attribution (Etalab 2.0 / ODbL 1.0) | Documentées | Séparation `ODbL 1.0` (OSM / Paris Data) et Licence Ouverte Etalab 2.0 (IGN) consignée |
| Couverture locale sur `D-013` | Partiellement confirmée | `BD ORTHO` `20 cm` (`27-08-2024`), objets `BD TOPO` v3.5 et `OSM`, `MNS` visible, 8 repères `2011` ; dalle/campagne `LiDAR HD` à confirmer |
| Précision relative inter-couches | Observée | Écarts relatifs et 2 croisements altimétriques indicatifs sans valoir certification absolue |
| Précision absolue `XY` et `Z` | Non certifiée | Pas de certification planimétrique absolue ni de rattachement géodésique IGN complet ; EMQ `75` absente de `RCQ_BDORTHO.zip` |
| Disponibilité `LAZ`/`COPC` locale | Non confirmée | Aucun téléchargement ; disponibilité effective et densité locale sur `D-013` non confirmées |
| Présence physique des repères (2026) | Non vérifiée | Fiches `2011` `EN SERVICE` et précision `XY` cartographique ; contrôle terrain 2026 non effectué |
| Complétude des objets `OSM` | Incomplète | ID du `way` cyclable (Boulevard de Magenta `#16`) et coordonnées des deux `way` absents des captures ponctuelles |
