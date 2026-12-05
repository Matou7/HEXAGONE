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
## Emprise officielle et source orthophotographique (D-013 active)

- **Centre actif (D-013 — Option 2 / Variante B)** : X = 653 332 m ; Y = 6 863 241 m (EPSG:2154 ; D-012 marquée Remplacée).
- **Bornes du carré (1 000 m x 1 000 m)** : X = [652 832 ; 653 832] ; Y = [6 862 741 ; 6 863 741].
- **Source orthophotographique** : BD ORTHO® RVB (IGNF_BD-ORTHO), prise de vue locale 27/08/2024, résolution native locale 20 cm (cpaut.jpg). Précision absolue du géoréférencement non certifiée.
- **Ordre d'audit I-003** : BD ORTHO (référence visuelle, identifiée mais non encore validée ; cpaut.jpg absent du dépôt, date locale 27/08/2024 et résolution native locale 20 cm annoncées, précision absolue du géoréférencement non certifiée) → BD TOPO (structure urbaine, non vérifiée) → LiDAR HD (relief/surfaces/hauteurs, non vérifiée) → OSM (complément urbain, non vérifiée) ; la géodésie reste un contrôle transversal (RGE ALTI en complément éventuel). Aucun téléchargement ni modification de données sans validation.

## Critères d'observation pour I-004, I-005 et I-006 (sans chiffres fictifs avant mesure)

Les critères suivants servent uniquement de cadre d'observation pour les futures phases de test sur la configuration matérielle de référence (et configurations Windows comparables), dans des conditions reproductibles. Aucun quota, budget ou chiffre de performance n'est figé avant mesure réelle (`Phase 1` verrouillée / non démarrée) :

- **Densité urbaine (I-004) :** observer la densité des bâtiments, la complexité géométrique, la précision/coût des collisions, la répétition maîtrisée des éléments modulaires ou secondaires, et le coût de génération/préparation sur `D-013` (`1 000 m × 1 000 m`, `EPSG:2154`), en distinguant géométrie réelle, adaptée et invention fictionnelle.
- **PNJ / Civils et circulation (I-005) :** observer la distinction entre entités proches et éloignées, les niveaux de simulation adaptés à la distance/visibilité, la fréquence de mise à jour des comportements et la cohérence de la circulation/navigation sans inventer de seuils arbitraires avant mesure.
- **Streaming spatial (I-006) :** observer le chargement et le déchargement des cellules, l'anticipation par préchargement, la continuité lors des transitions entre cellules et le comportement de secours en cas de retard de chargement ou de demi-tour rapide.
