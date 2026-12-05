# MASTER_STATUS — État officiel

2026-12-05 — **État global : CONCEPTION**

## Réalité actuelle
- [x] Dépôt documentaire initialisé sur la branche de travail.
- [x] Vision, contraintes, architecture cible et gouvernance documentées.
- [x] Procédure de transmission inter-IA ajoutée au dépôt.
- [x] Méthode de bilan et d'orientation stratégique en fin de palier documentée.
- [x] Contrôle GitHub Actions du dépôt vérifié avec un résultat enregistré. (Run #61 (commit de reference audite c878caba ; HEAD local 291e748) — SUCCESS (déclenché sur `3c09957` ; dernier commit poussé sur `docs/socle-fondateur` : `291e748` ; valide les contrôles documentaires du workflow, pas les données géographiques)
- [ ] Version exacte d'Unreal Engine choisie.
- [ ] Projet Unreal créé.
- [ ] Prototype jouable de la zone pilote.
- [ ] Persistance implémentée.
- [ ] Mesures de performance reproductibles.
- [ ] Périmètre solo validé.

## Statuts
NON COMMENCÉ ; CONCEPTION ; EN COURS ; DÉVELOPPÉ ; COMPILÉ ; TESTÉ ; VALIDÉ ; BLOQUÉ.

## Suivi
| Domaine | État | Critère de sortie |
|---|---|---|
| Vision | CONCEPTION | Périmètre approuvé |
| Documentation et transfert inter-IA | DÉVELOPPÉ | Guide de reprise, point d'entrée et règles versionnés ; essai par une IA externe encore à réaliser |
| Bilan stratégique des paliers | DÉVELOPPÉ | Procédure et modèle versionnés ; première application réelle en fin de palier à venir |
| Projet moteur | NON COMMENCÉ | Projet créé et ouvrable sur version fixée |
| Monde pilote | NON COMMENCÉ | Zone traversable, cohérente et mesurée |
| Streaming | CONCEPTION | Transitions sans perte d'état |
| Génération | CONCEPTION | Résultats déterministes et contrôlés |
| Persistance | CONCEPTION | États sauvegardés/rechargés sans doublon |
| Performance | NON COMMENCÉ | Mesures reproductibles |
| Tests | CONCEPTION | Plan exécutable |

## Validation documentaire
La procédure de transmission est présente dans `MASTER/AI_START_HERE.md` et `MASTER/MASTER_HANDOFF.md`. Elle est écrite, mais n'a pas encore été éprouvée par une IA indépendante.

Le bilan stratégique de fin de palier est défini dans `MASTER/MASTER_STAGE_REVIEW.md`. Il n'a pas encore été appliqué à un palier réel.

Ne pas déclarer ces procédures testées ou validées avant un essai réel.

Un statut COMPILÉ, TESTÉ ou VALIDÉ exige une preuve : date, commit, environnement, version, commande/procédure et résultat. Sans preuve, ne pas revendiquer ce statut.
## Statut I-002, I-003 et phases (référence D-013 active)

- **I-002** : Résolu sur définition géométrique et documentaire (D-013 active : X = 653 332 m, Y = 6 863 241 m, EPSG:2154, bornes X = [652 832 ; 653 832], Y = [6 862 741 ; 6 863 741]), avec **précision absolue du géoréférencement non certifiée**. D-012 marquée Remplacée.
- **I-003** : Ouverte (ordre officiel : `BD ORTHO` vérifiée avec réserves [preuve `Docs/WORLD/preuves/cpaut.png` archivée ; audit Docs/WORLD/preuves/AUDIT_BD_ORTHO.md et Licence Ouverte Etalab 2.0 documentés ; précision planimétrique absolue locale reste non certifiée], `BD TOPO` disponibilité locale confirmée sur D-013 [audit Docs/WORLD/preuves/AUDIT_BD_TOPO.md : `BATIMENT0000000245187724`, `TRONROUT0000000338279029`] ; qualité en observation préliminaire et précision absolue non certifiée, `LiDAR HD` vérifiée avec réserves sur D-013 [audit Docs/WORLD/preuves/AUDIT_LIDAR_HD.md : `MNS` visible sur D-013, fiche XML `IGNF_MNT-LIDAR-HD` et carte au `03/12/2026` consignées] ; campagne/dalle/millésime locaux, disponibilité effective sur le carré de 1 km2, nuage classifié vérifié et précision absolue non certifiés, `OSM` disponibilité locale confirmée autour de la Place de la République / D-013 [audit Docs/WORLD/preuves/AUDIT_OSM.md : `node 338489577` `X=653294.43 m / Y=6863227.57 m`, `way` cyclable Boulevard de Magenta v16, `way 63645082` Bâtiment v8] ; qualité en observation préliminaire, ID/coordonnées `way` à compléter et précision absolue non certifiée ; `Géodésie` vérifiée avec réserves au `2026-12-05` [audit Docs/WORLD/preuves/AUDIT_GEODESIE.md : anomalies d'accès/`429` sur `cartes.gouv.fr` consignées, complétées par 8 repères de nivellement `EN SERVICE` (`2011`) autour de `Place de la République` sur `D-013` via Paris Data `plan-de-voirie-repere-de-nivellement` (ODbL), avec `ALTITUDE_NVP` et `ALTITUDE_IGN69` distincts et reprojetés `EPSG:2154` ; précision planimétrique absolue `XY` cartographique non certifiée et rattachement géodésique IGN complet non établi] ; `RGE ALTI` traité comme source complémentaire éventuelle après ce cadre).
- **Phase 0** : Ouverte. **Phase 1** : Non démarrée. Aucun téléchargement, aucune modélisation, aucun import Unreal Engine.
## Synchronisation audit & CI (2026-12-05)
- **Branche active :** `docs/socle-fondateur` (`main` non modifiée ; `85` commits d'avance / `0` de retard sur `main` constatés lors du dernier audit).
- **Dernier commit local pousse :</strong> `291e748` (`291e7482bcd96224ca6163856fb6a7f8e265457f`) ; dernier commit audite avec `Run #61` (`SUCCESS`) : `c878caba`.
- **Emprise active :</strong> `D-013` (`X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, `EPSG:2154`, `1 000 m x 1 000 m`).
- **Etat des etapes :</strong> `I-002` résolue avec réserve de précision absolue ; `I-003` **ouverte** ; `Phase 0` **ouverte** ; `Phase 1` **verrouillée / non démarrée** ; aucun téléchargement massif ni import Unreal Engine 5.
