# MASTER_RULES — Règles de projet

## Gouvernance
- La branche principale reste stable ; toute évolution substantielle passe par une branche dédiée et une revue.
- Pas de réécriture forcée de l'historique, suppression massive ou changement destructif sans autorisation explicite.
- MASTER_STATUS fait autorité sur l'état ; MASTER_ARCHITECTURE sur l'architecture ; MASTER_DECISIONS sur l'historique des choix.
- Toute IA entrante doit lire le point d'entrée inter-IA et le guide de reprise avant de proposer des changements.
- Le dépôt, et non la mémoire d'une IA, porte les décisions et l'état durable du projet.

## Qualité
- Chaque fonctionnalité possède des critères d'acceptation observables.
- Tester les systèmes critiques indépendamment lorsque possible.
- Préférer une solution simple démontrable à une architecture ambitieuse non éprouvée.
- Mesurer avant d'optimiser ; documenter compromis et limites.
- Distinguer intention, conception, implémentation, compilation, test et validation.

## Transmission inter-IA
- Ne jamais supposer qu'une IA précédente a terminé une tâche sans preuve versionnée.
- Commencer par vérifier dépôt, branche, commit et état réel.
- Ne pas inventer les accès, fichiers locaux, tests, versions ou résultats absents du dépôt.
- Demander au propriétaire les autorisations externes nécessaires ; ne jamais stocker de secrets dans Git.
- Mettre à jour les documents MASTER affectés à chaque évolution substantielle.

## Bilan et orientation après chaque palier
- Chaque fin de palier doit produire un bilan factuel appuyé par des preuves.
- L'IA doit étudier plusieurs suites possibles, comparer bénéfices, coûts, risques, dépendances et cohérence avec la vision.
- L'IA doit désigner une recommandation principale et justifier pourquoi elle est la plus pertinente à ce stade.
- Les alternatives et leurs limites doivent rester visibles ; ne pas orienter artificiellement vers une option.
- La recommandation ne constitue jamais une autorisation : le propriétaire choisit et valide le démarrage du palier suivant.
- Utiliser `MASTER/MASTER_STAGE_REVIEW.md` et compléter le modèle de passation.

## Ressources
Vérifier licence, attribution, provenance et restrictions. Ne publier aucun secret, donnée personnelle, clé ou ressource protégée. Un dépôt public ne rend pas les contenus libres de réutilisation.

## Dépendances
Limiter les dépendances, fixer les versions utiles, éviter les services en ligne obligatoires au mode solo.

## Modifications du monde
Pour toute modification de topologie, streaming, génération ou persistance, examiner cellules voisines, frontières, identifiants, connexions, chargement, déchargement, rechargement et sauvegardes.