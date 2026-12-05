# Bilan formel de Phase 0 — HEXAGONE (Référence D-013)

- **Date d'arbitrage :** `2026-12-05`
- **Branche de travail :** `docs/socle-fondateur` (commit de clôture audité `3216e32` / `3216e32415f643bc67992278376ca56e30f97f30`, contrôle CI `Run #66` — `SUCCESS`)
- **Statut acté :** `Phase 0` **Clôturée avec réserves** ; `I-003` **Ouverte** ; `I-002` **Résolue avec réserve** ; `Phase 1` **Verrouillée / non démarrée** ; `main` **Hors périmètre / non modifiée**.

## 1. État réel des livrables de Phase 0
- **Documents `MASTER` :** vision, contraintes, architecture cible, procédure de transmission inter-IA, méthode `MASTER_STAGE_REVIEW.md`, `MASTER_ROADMAP.md` (critères de sortie enrichis) et `MASTER_STATUS.md` synchronisés.
- **Audits géographiques (`Docs/WORLD/preuves/`) :** `AUDIT_BD_ORTHO.md`, `AUDIT_BD_TOPO.md`, `AUDIT_LIDAR_HD.md`, `AUDIT_OSM.md` et `AUDIT_GEODESIE.md` versionnés avec réserves explicites.
- **Livrables moteur / `Phase 1` :** aucune version d'Unreal Engine verrouillée, aucun projet Unreal créé, aucune scène jouable, aucune mesure de performance, aucun import Unreal Engine 5.

## 2. Audit des décisions D-001 à D-013
- **`D-001` à `D-006` (cadrage, mode solo, cible `0 €`, garde-fous d'exécution) :** respectées ; aucun achat logiciel obligatoire, aucun serveur payant requis pour le solo, aucun téléchargement massif.
- **`D-007` à `D-011` :** repères structurels de conception conservés (dont `Zone A`, `Zone B`, `Zone C` sur `D-010` et cadrage `D-011`).
- **`D-012` :** marquée `Remplacée` suite à la consolidation de la dalle pilote.
- **`D-013` :** référence active (`1 000 m × 1 000 m`, centre `X = 653 332 m`, `Y = 6 863 241 m`, bornes `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, `EPSG:2154`) ; définition géométrique et documentaire posée, précision absolue non certifiée.

## 3. État individuel des issues I-001 à I-010 (reprise de MASTER_ISSUES.md)

| ID | Sujet | Risque & action (`MASTER_ISSUES.md`) | État exact | Dépendance `Phase 1` |
|---|---|---|---|---|
| `I-001` | Version Unreal | Évolution des outils/compatibilité — comparer versions et tester sur machine cible | **Ouvert** | Critique : verrouillage de version et test sur PC cible requis au démarrage de `Phase 1` |
| `I-002` | Taille de zone | Dérive du périmètre — polygone pilote de 1 km² fixé en `EPSG:2154` autour de République (`D-010`, `D-011`, `D-013` active ; `D-012` remplacée) | **Résolu sur définition géométrique et documentaire ; précision absolue du géoréférencement non certifiée** | Encadre l'emprise du prototype gris ; la précision absolue reste subordonnée à `I-003` |
| `I-003` | Données géographiques | Licence, qualité, précision — inventorier sources et obligations | **Ouvert** (5 sources auditées avec réserves ; sous-risques consignés en Section 5) | Encadre toute exploitation de données réelles en `Phase 1` (aucun téléchargement massif ni import sans levée ou encadrement explicite) |
| `I-004` | Densité urbaine | Coût CPU/GPU/mémoire — prototyper une rue et mesurer | **Ouvert** | Directement liée au prototype gris de République et aux mesures de `Phase 1` |
| `I-005` | PNJ/circulation | Simulation coûteuse ou artificielle — définir niveaux de simulation | **Ouvert** | Hors périmètre `Phase 0` ; à traiter après faisabilité géométrique et budget perf |
| `I-006` | Streaming | Pop-in, frontières incohérentes, pics mémoire — tester transitions et voisinage | **Ouvert** | À tester dès les mesures de chargement en `Phase 1` et l'extension `Phase 3` |
| `I-007` | Persistance | Perte ou duplication d'état — définir identifiants et migrations | **Ouvert** | Hors périmètre `Phase 0` ; prérequis architecture avant `Phase 2` |
| `I-008` | Sauvegarde | Corruption ou régression — définir format versionné et tests | **Ouvert** | Hors périmètre `Phase 0` ; requis pour la tranche verticale `Phase 2` |
| `I-009` | Performances | 8 Go VRAM et 16 Go RAM potentiellement limitants — mesurer tôt et ajuster la portée | **Ouvert** | Critique : budget mémoire/VRAM et mesures reproductibles au cœur de `Phase 1` |
| `I-010` | Coût de production | Volume d'actifs sous-estimé — construire une tranche verticale | **Ouvert** | Encadre la sobriété du prototype gris `Phase 1` puis de la tranche verticale `Phase 2` |

## 4. Synthèse des preuves géographiques (D-013)
- **`BD ORTHO` :** produit local identifié (`IGNF_BD-ORTHO` / `ORTHOIMAGERY.ORTHOPHOTOS`, `27-08-2024`, résolution `20 cm`, `EPSG:2154`, `Licence Ouverte Etalab 2.0`, preuve `Docs/WORLD/preuves/cpaut.png`) ; précision absolue locale non certifiée.
- **`BD TOPO` :** objets et cotes altimétriques relevés (`BATIMENT0000000245187724`, `TRONROUT0000000338279029`, croisements `BATIMENT0000000245187689` vs `rn10040` harmonisé en `EPSG:2154` et `BATIMENT0000000245187933` caserne Vérines vs `rn39017`, `rn39018`, `rn39014` ; `precision_altimetrique = 2,5 m`, `precision_planimetrique = 3,0 m`) ; qualité locale préliminaire, précision absolue non certifiée.
- **`LiDAR HD` :** `MNS` visible sur République/`D-013`, fiche XML `IGNF_MNT-LIDAR-HD` (`Etalab 2.0`), test au clic `MNT` (`info.jpg`) constatant un raster d'ombrage non interrogeable (`Pas d'infos disponibles`) ; campagne, dalle `1 km × 1 km`, date de vol et disponibilité effective du nuage classifié `LAZ`/`COPC` non confirmés sans téléchargement.
- **`OSM` (`ODbL 1.0`) :** `node 338489577` (`v10`) reprojeté en `EPSG:2154` (`X = 653 294,43 m`, `Y = 6 863 227,57 m`), `way` cyclable `Boulevard de Magenta` (`v16`) et `way 63645082` (`v8`) relevés, licences isolées ; ID du `way` cyclable et coordonnées des deux `way` absents des captures, pas d'extraction massive en `Phase 0`.
- **`Géodésie` :** anomalies/`429` `cartes.gouv.fr` consignées ; 8 repères Paris Data (`EN SERVICE`, `2011`, `ODbL`) reprojetés en `EPSG:2154` avec `ALTITUDE_NVP` et `ALTITUDE_IGN69` séparés (écart `+0,332 m`) et correction `rn10040` (`21,33 m`) appliquée ; précision `XY` cartographique non certifiée, rattachement géodésique IGN complet non établi, contrôle terrain 2026 absent.

## 5. Limites, preuve sur `main` et traitement des risques de `I-003`
- **Preuve sur `main` :** aucune opération, aucun commit ni aucun push n'ont ciblé `main` ; la référence distante `origin/main` vérifiée sur GitHub conserve le SHA `5f2c0ddc303f48fb07d057aea0e67ae28738acb5`, et `git rev-list --left-right --count origin/main...origin/docs/socle-fondateur` retourne `0 90` au commit `3216e32415f643bc67992278376ca56e30f97f30` (`0` commit de `main` manquant sur `docs/socle-fondateur`, `90` commits d'avance).

| Risque / limite identifié | Traitement acté en Phase 0 |
|---|---|
| `LiDAR HD` non confirmé localement (campagne, dalle, nuage `LAZ`/`COPC` sans téléchargement) | Accepté comme inconnue pour le cadrage |
| `Way` `OSM` incomplets (ID cyclable et coordonnées des deux `way` absents des captures) | Accepté comme limite documentaire |
| Précision planimétrique `XY` non certifiée (fiche cartographique non topographique, pas de point `XY` indépendant certifié) | Réserve maintenue |
| Contrôle terrain 2026 absent (statut `EN SERVICE` 2011 non vérifié physiquement sur site) | Vérification reportée |
| Faisabilité moteur non démontrée (aucun projet Unreal, scène ou mesure de performance) | Hors périmètre de Phase 0 |

## 6. Trois scénarios de sortie
- **Scénario 1 (retenu) :** clôture formelle de `Phase 0` avec réserves et acceptation explicite des risques, maintien de `I-003` ouverte et maintien de `Phase 1` verrouillée.
- **Scénario 2 :** maintien de `Phase 0` ouverte avec poursuite d'investigations supplémentaires sans téléchargement massif.
- **Scénario 3 :** maintien de `Phase 0` ouverte en attente d'un arbitrage différé.

## 7. Recommandation argumentée
Le **Scénario 1** est retenu : le socle documentaire et les limites de `D-013` sont suffisamment tracés pour clore la phase de cadrage avec réserves sans prolonger indéfiniment `Phase 0` ni feindre une certitude absolue.

## 8. Arbitrage final (acté)
- **`Phase 0` :** Clôturée avec réserves.
- **`I-003` :** Maintenue ouverte avec qualification fine de ses sous-risques.
- **`Phase 1` :** Verrouillée / non démarrée (aucun import Unreal Engine 5, aucun téléchargement massif, `main` intacte).