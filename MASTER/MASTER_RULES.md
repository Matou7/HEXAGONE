# MASTER_RULES — Règles de projet

## Gouvernance
- La branche principale reste stable ; toute évolution substantielle passe par une branche dédiée et une revue.
- Pas de réécriture forcée de l'historique, suppression massive ou changement destructif sans autorisation explicite.
- MASTER_STATUS fait autorité sur l'état ; MASTER_ARCHITECTURE sur l'architecture ; MASTER_DECISIONS sur l'historique des choix.

## Qualité
- Chaque fonctionnalité possède des critères d'acceptation observables.
- Tester les systèmes critiques indépendamment lorsque possible.
- Préférer une solution simple démontrable à une architecture ambitieuse non éprouvée.
- Mesurer avant d'optimiser ; documenter compromis et limites.

## Ressources
Vérifier licence, attribution, provenance et restrictions. Ne publier aucun secret, donnée personnelle, clé ou ressource protégée. Un dépôt public ne rend pas les contenus libres de réutilisation.

## Dépendances
Limiter les dépendances, fixer les versions utiles, éviter les services en ligne obligatoires au mode solo.

## Modifications du monde
Pour toute modification de topologie, streaming, génération ou persistance, examiner cellules voisines, frontières, identifiants, connexions, chargement, déchargement, rechargement et sauvegardes.