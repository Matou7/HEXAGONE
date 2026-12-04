# MASTER_WORLD_GENERATION — Construction du monde

## Stratégie hybride
1. Données géographiques ouvertes pour la structure lorsque licence et qualité conviennent.
2. Création manuelle des lieux emblématiques et espaces importants.
3. Génération contrôlée des éléments secondaires et répétitifs.
4. Revue humaine et technique avant intégration.

## Déterminisme
À version de données, paramètres et graines identiques, le résultat doit être identique. Les éléments définissant la géographie ne changent pas au gré des chargements.

## Chaîne de production
Source → contrôle de licence/provenance → normalisation → validation géométrique → génération/import → revue visuelle → intégration versionnée.

## Données ouvertes
OpenStreetMap peut être étudié. Avant extraction ou redistribution, vérifier ODbL, attribution et éventuelles obligations de partage à l'identique selon l'usage. Conserver source et date d'extraction.

## Garde-fous
Vérifier connexions des rues, accès, collisions, pentes, intersections, trottoirs, repères d'orientation et continuité entre cellules. Distinguer géométrie réelle, adaptée et invention fictionnelle. Versionner paramètres et sources.

Aucun générateur n'est implémenté ici. PCG est une piste à prototyper, pas une solution automatique complète.