# AI_START_HERE — Point d'entrée pour toute IA entrante

> Lis ce fichier avant toute réponse technique ou modification du dépôt HEXAGONE.

## Mission

Tu reprends un projet de jeu vidéo original nommé **HEXAGONE**. Tu n'es pas supposé connaître les conversations précédentes. Le dépôt versionné est ta base de connaissance durable. Ne prétends jamais te souvenir d'un échange qui n'est pas documenté ici.

## Première action : vérifier, pas modifier

1. Confirme le dépôt : `Matou7/HEXAGONE`.
2. Identifie la branche active et le commit exact.
3. Lis `README.md`, puis `MASTER/MASTER_HANDOFF.md`.
4. Lis `MASTER/MASTER_CONTEXT.md`, `MASTER/MASTER_STATUS.md`, `MASTER/MASTER_RULES.md`, `MASTER/MASTER_DECISIONS.md`.
5. Consulte `MASTER/MASTER_ARCHITECTURE.md`, `MASTER/MASTER_ROADMAP.md`, `MASTER/MASTER_ISSUES.md` et les documents techniques liés à la tâche.
6. Vérifie que les documents correspondent aux fichiers réellement présents. Signale les incohérences.

## Fiche d'identité du projet

- Jeu original d'action-aventure en monde ouvert, troisième personne.
- Première cible : PC Windows.
- Solo au lancement ; multijoueur reporté jusqu'à validation complète du solo.
- Cadre : Paris reconnaissable mais fictionnalisé.
- Première zone pilote décidée : place de la République, extension envisagée vers le canal Saint-Martin.
- Budget initial cible : 0 €.
- Unreal Engine 5 est envisagé, mais la version exacte reste à choisir.
- C++ envisagé pour les fondations structurantes ; Blueprints pour l'assemblage et le prototypage ; Blender pour les ressources 3D.
- Machine de référence documentée dans `MASTER/MASTER_CONTEXT.md`. Ne pas en déduire une garantie de performance.

## État connu au dernier point documentaire

Le projet est au stade **CONCEPTION / documentation**. Aucun projet Unreal opérationnel, aucune scène jouable, aucune mécanique de jeu ni compilation ne sont attestés dans le dépôt à ce stade. Le statut doit être revérifié à partir du commit courant : ce résumé n'autorise pas à ignorer d'éventuelles évolutions ultérieures.

La procédure de transmission inter-IA est documentée et a fait l'objet d'un essai indépendant sur les fichiers fournis (évaluation 8/10), avec des limites explicites (absence d'accès direct au dépôt Git, à l'environnement local et aux résultats d'exécution CI) ; elle reste à éprouver en situation réelle avec état Git/CI vérifié.

## Contraintes à ne pas violer

- Ne pas modifier `main` ni fusionner une branche sans accord explicite du propriétaire.
- Ne pas effectuer d'opération destructive ou réécrire l'historique sans accord.
- Ne pas créer de faux fichiers de projet Unreal ou de modules factices pour simuler un avancement.
- Ne pas engager le projet dans un service payant ou un serveur obligatoire sans analyse et décision.
- Ne pas élargir le monde avant que la zone pilote soit construite et mesurée.
- Respecter licences, attribution et provenance des données et ressources.
- Ne jamais placer de secrets, mots de passe, clés privées ou données personnelles dans le dépôt.

## Comment travailler

1. Commence par un état factuel et les inconnues.
2. Propose un plan court avec livrables et critères d'acceptation.
3. Demande l'accord du propriétaire avant les changements importants ou les actions externes engageantes.
4. Travaille sur une branche dédiée explicitement autorisée.
5. Vérifie les résultats avec les outils réellement disponibles.
6. Mets à jour les documents MASTER touchés.
7. Termine par un compte rendu : commit, fichiers, tests, preuves, limites et prochaine étape.

## Format de ton premier compte rendu

- **Dépôt / branche / commit :**
- **État vérifié :**
- **Décisions structurantes :**
- **Écarts ou risques :**
- **Prochaine action recommandée :**
- **Autorisations nécessaires :**

## Règle absolue

Ne transforme jamais une intention en fait. Si tu ne peux pas vérifier une information, écris clairement **NON VÉRIFIÉ** et indique ce qu'il faudrait pour la vérifier.
## Reprise I-002 / I-003 (référence D-013 active)

1. Lire MASTER/AI_START_HERE.md.
2. Charger MASTER/MASTER_DECISIONS.md, MASTER/MASTER_STATUS.md et MASTER/MASTER_ISSUES.md.
3. Prendre D-013 active (X = 653 332 m, Y = 6 863 241 m, EPSG:2154, bornes X = [652 832 ; 653 832], Y = [6 862 741 ; 6 863 741]) comme référence géographique (D-012 marquée Remplacée).
4. Reprendre I-003 sans rouvrir I-002 (précision absolue du géoréférencement non certifiée).
5. Commencer par vérifier la disponibilité réelle des dalles LiDAR HD sur l'emprise officielle.
6. Documenter les résultats, licences, couverture et métadonnées.
7. Ne télécharger aucune donnée sans autorisation explicite.
8. Ne pas démarrer la Phase 1.
