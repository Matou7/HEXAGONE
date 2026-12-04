# MASTER_STATUS — État officiel

**Mise à jour :** 2026-12-04 — **État global : CONCEPTION**

## Réalité actuelle
- [x] Dépôt documentaire initialisé sur la branche de travail.
- [x] Vision, contraintes, architecture cible et gouvernance documentées.
- [x] Procédure de transmission inter-IA ajoutée au dépôt.
- [x] Méthode de bilan et d'orientation stratégique en fin de palier documentée.
- [x] Contrôle GitHub Actions du dépôt vérifié avec un résultat enregistré. (Run #30 / run `47391240898` `SUCCESS` sur commit `a814d5c`, URL : `https://github.com/Matou7/HEXAGONE/actions/runs/47391240898` — contrôle strictement documentaire de présence/non-vacuité des fichiers requis et d'absence de marqueurs de conflit ; ne valide ni la géographie, ni la licence/précision des données, ni le fonctionnement du jeu).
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
- **I-003** : Ouverte (ordre officiel : `BD ORTHO` vérifiée avec réserves [preuve `Docs/WORLD/preuves/cpaut.png` archivée ; audit Docs/WORLD/preuves/AUDIT_BD_ORTHO.md et Licence Ouverte Etalab 2.0 documentés ; précision planimétrique absolue locale reste non certifiée], `BD TOPO` vérifiée avec réserves [audit Docs/WORLD/preuves/AUDIT_BD_TOPO.md et Licence Ouverte Etalab 2.0 documentés ; preuve locale D-013, millésime Paris 75 et précision absolue non certifiés], `LiDAR HD` vérifiée avec réserves [audit Docs/WORLD/preuves/AUDIT_LIDAR_HD.md et Licence Ouverte Etalab 2.0 documentés ; campagne locale Paris 75, disponibilité D-013 et précision absolue non certifiés], `OSM` vérifiée avec réserves [audit Docs/WORLD/preuves/AUDIT_OSM.md et licence ODbL 1.0 documentés ; horodatage local D-013 et précision absolue non certifiés] ; `RGE ALTI` traité comme source complémentaire éventuelle après ce cadre).
- **Phase 0** : Ouverte. **Phase 1** : Non démarrée. Aucun téléchargement, aucune modélisation, aucun import Unreal Engine.

