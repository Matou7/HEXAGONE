# MASTER_HANDOFF — Guide de reprise inter-IA

**Rôle :** permettre à toute IA, tout assistant ou contributeur humain de reprendre HEXAGONE à partir du dépôt, sans dépendre d'une conversation antérieure.

## 1. Point d'entrée obligatoire

1. Lire `README.md`.
2. Lire `MASTER/AI_START_HERE.md` : protocole d'accueil et de vérification.
3. Lire ce fichier.
4. Lire `MASTER/MASTER_CONTEXT.md`, `MASTER/MASTER_STATUS.md`, `MASTER/MASTER_RULES.md` et `MASTER/MASTER_DECISIONS.md`.
5. Lire `MASTER/MASTER_ARCHITECTURE.md`, `MASTER/MASTER_ROADMAP.md`, `MASTER/MASTER_ISSUES.md` et les documents de domaine pertinents avant toute intervention.
6. Pour clôturer un palier, appliquer `MASTER/MASTER_STAGE_REVIEW.md`.

## 2. Vérifier avant de travailler

- Identifier le dépôt, la branche, le commit courant et les éventuelles modifications locales.
- Vérifier que la branche de travail est bien celle autorisée par le propriétaire du projet.
- Comparer les fichiers et l'état réel du dépôt avec `MASTER_STATUS.md`.
- Ne jamais supposer qu'un fichier, un outil, un moteur, un plugin ou un environnement local existe parce qu'il est décrit comme futur ou envisagé.
- Si l'accès au dépôt, à l'historique ou à l'environnement est incomplet, le signaler avant toute conclusion.

## 3. Source de vérité et hiérarchie

- `MASTER_STATUS.md` : état factuel actuel.
- `MASTER_DECISIONS.md` : décisions approuvées et historique.
- `MASTER_CONTEXT.md` : vision, périmètre et contraintes.
- `MASTER_ARCHITECTURE.md` : architecture cible, pas preuve d'implémentation.
- `MASTER_ROADMAP.md` : séquence de travail et critères de sortie.
- `MASTER_ISSUES.md` : risques, inconnues et blocages.
- `MASTER_STAGE_REVIEW.md` : méthode obligatoire de bilan et de choix de la suite.
- Documents de domaine : précisions techniques spécialisées.

En cas de contradiction, ne pas choisir silencieusement : identifier le conflit, vérifier les commits et demander arbitrage au propriétaire si nécessaire. Le statut réel prévaut sur une ambition écrite.

## 4. Gouvernance non négociable

- La branche principale `main` doit rester intacte sans autorisation explicite du propriétaire.
- Travailler dans une branche dédiée et annoncer clairement son nom.
- Ne jamais fusionner, supprimer une branche, réécrire l'historique ou effectuer une opération destructive sans autorisation explicite.
- Ne pas créer de faux projet Unreal, de fichiers factices ou de modules vides pour simuler un avancement.
- Ne pas ajouter de service payant, de serveur obligatoire ou de dépendance lourde sans analyse et décision.
- Solo au lancement ; aucun multijoueur à implémenter avant validation complète du solo.
- Respecter les licences, attributions et restrictions des données et ressources tierces.

## 5. Discipline de preuve

Distinguer strictement : NON COMMENCÉ, CONCEPTION, EN COURS, DÉVELOPPÉ, COMPILÉ, TESTÉ, VALIDÉ et BLOQUÉ.

Pour toute affirmation de compilation, test ou validation, consigner au minimum :
- date ;
- commit ou révision ;
- système et matériel utilisés ;
- version du moteur et des outils ;
- commande ou procédure exacte ;
- résultat observé, y compris les échecs.

Une capture isolée ou un document de conception ne prouve pas qu'une fonctionnalité fonctionne.

## 6. Cycle de travail attendu

Pour chaque tâche :
1. Reformuler l'objectif et les critères d'acceptation.
2. Examiner l'existant et ses dépendances.
3. Proposer le périmètre de modification avant une opération risquée.
4. Modifier uniquement la branche autorisée.
5. Exécuter les validations réalisables ; ne pas inventer les résultats manquants.
6. Mettre à jour les documents MASTER concernés dans le même cycle.
7. Fournir un compte rendu avec fichiers, commits, preuves, limites et prochaine action.

## 7. Compte rendu de reprise obligatoire

Au début d'une nouvelle prise en charge, produire un état bref :
- dépôt et branche vérifiés ;
- commit examiné ;
- état réel du projet ;
- décisions structurantes ;
- blocages et inconnues ;
- prochaine tâche recommandée ;
- actions qui nécessitent l'accord du propriétaire.

## 8. Bilan obligatoire à chaque fin de palier

Ne pas se contenter d'annoncer qu'un palier est terminé. Appliquer intégralement `MASTER/MASTER_STAGE_REVIEW.md` : preuves, bilan, plusieurs scénarios possibles pour la suite, comparaison, recommandation argumentée et décision réservée au propriétaire. La recommandation de l'IA est consultative ; elle ne vaut pas autorisation de lancer le palier suivant.

## 9. Limites de transfert

Le dépôt transmet la vision, les décisions, les fichiers versionnés et les preuves qui y sont consignées. Il ne transmet pas automatiquement :
- les conversations privées ou la mémoire d'une IA ;
- les fichiers locaux non commités ;
- les logiciels installés et leurs configurations ;
- les identifiants, secrets ou autorisations de comptes ;
- les tests réalisés mais non documentés.

Le propriétaire doit fournir ou autoriser séparément tout accès externe nécessaire. Ne jamais demander ni enregistrer de mot de passe ou secret dans le dépôt.

## Directives de reprise et interdictions (référence D-013 active)

- **Photographie de reprise de référence :** branche `docs/socle-fondateur` au commit `7ce7845` (`Run #91` — `SUCCESS`, `115` commits d'avance / `0` de retard sur `origin/main` à `5f2c0dd`) ; `Phase 0` clôturée avec réserves (`3216e32` / `Run #66`), `Phase 1` verrouillée / non démarrée ; protocole préparatoire `P1-01` à `P1-07` consigné dans `Tests/README.md` (non exécuté).
- **Emprise active :** utiliser `D-013` active (`X = 653 332 m`, `Y = 6 863 241 m`, `EPSG:2154`, bornes `X = [652 832 ; 653 832]`, `Y = [6 862 741 ; 6 863 741]`, emprise `1 000 m × 1 000 m`) ; `D-012` est marquée `Remplacée` (`D-005` reste `À confirmer`) ; `D-010` et `D-011` sont conservées dans l'historique des décisions.
- **État global des issues (`I-001` à `I-010`) :**
  - `I-002` : résolue sur définition géométrique et documentaire (précision absolue du géoréférencement non certifiée).
  - `I-001` (ouverte) : 6 critères d'évaluation et méthode d'arbitrage à 3 niveaux (éligibilité documentaire, adéquation théorique, validation pratique différée à l'ouverture de `Phase 1`) ; aucune version d'Unreal Engine sélectionnée.
  - `I-003` (ouverte) : ordre officiel (`BD ORTHO` → `BD TOPO` → `LiDAR HD` → `OSM`), géodésie en contrôle transversal, `RGE ALTI` en complément éventuel, et séparation stricte `Licence Ouverte Etalab 2.0` vs `ODbL 1.0`.
  - `I-004`, `I-005`, `I-006` (ouvertes) : critères d'observation consignés dans `MASTER/MASTER_WORLD_GENERATION.md` pour la densité urbaine, les PNJ/Civils et la circulation, et le streaming spatial, sans mesure pratique ni validation moteur.
  - `I-007` et `I-008` (ouvertes) : convention d'identifiants stables (`I-007` — `Stratégie A` : 5 exigences + 3 règles supplémentaires, format technique concret ouvert, blocage d'écrasement sur collision à durcir avant implémentation) et règles de sauvegarde/migration dans `MASTER/MASTER_WORLD_PERSISTENCE.md`, non validées par des tests.
  - `I-009` (ouverte) : matériel de référence (`i5-12400F`, `16 Go` DDR4 `2133 MT/s` sans XMP, `RTX 3060 Ti 8 Go`, Windows 11 Pro Build 26300, SSD NVMe MSI M450 + SSD SATA Kingston SUV400) et règles de portabilité multi-PC Windows dans `MASTER/MASTER_PERFORMANCE.md` ; budgets mémoire/seuils provisoires non mesurés.
  - `I-010` (ouverte) : sobriété de production solo à `0 €` dans `MASTER/MASTER_WORLD_GENERATION.md` (`Zone A / B / C` sur `D-013`, 4 familles d'actifs / ressources, 3 goulets d'étranglement), validation reportée à une tranche verticale future.
- **Point focal de reprise :** poursuivre la consolidation documentaire (notamment l'éligibilité documentaire de niveau 1 d'`I-001` sans installation ni choix de version) avant toute demande d'ouverture de `Phase 1`.
- **Interdictions :** aucun téléchargement massif ni extraction Overpass/PBF, aucun achat matériel ou logiciel, aucun serveur payant requis pour le solo, aucune installation ni création de projet ou import Unreal Engine 5, aucun benchmark, aucun démarrage de `Phase 1`, aucune modification de `main` (`5f2c0dd`) sans accord explicite.

**Règle finale :** une IA entrante doit d'abord comprendre et vérifier, ensuite seulement proposer ou modifier.
