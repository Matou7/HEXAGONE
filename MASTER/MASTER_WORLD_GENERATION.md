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
- **Source orthophotographique** : BD ORTHO® RVB (IGNF_BD-ORTHO), prise de vue locale 27/08/2024, résolution native locale 20 cm (archive locale `Docs/WORLD/preuves/cpaut.png` ; `AUDIT_BD_ORTHO.md`). Précision absolue du géoréférencement non certifiée.
- **Ordre d'audit I-003** : BD ORTHO (référence visuelle, vérifiée avec réserves ; `Docs/WORLD/preuves/cpaut.png` archivé, date locale 27/08/2024 et résolution native locale 20 cm relevées, précision absolue du géoréférencement non certifiée) → BD TOPO (disponibilité locale sur `D-013` et réserves dans `AUDIT_BD_TOPO.md`) → LiDAR HD (vérifiée avec réserves sur `D-013` dans `AUDIT_LIDAR_HD.md` ; dalle/campagne/disponibilité locale et précision absolue à confirmer) → OSM (disponibilité locale et réserves dans `AUDIT_OSM.md`) ; la géodésie reste un contrôle transversal (vérifiée avec réserves dans `AUDIT_GEODESIE.md` ; `RGE ALTI` en complément éventuel ; synthèse `Docs/WORLD/preuves/SYNTHESE_I003_D013.md`). Aucun téléchargement ni modification de données sans validation.

## Critères d'observation pour I-004, I-005 et I-006 (sans chiffres fictifs avant mesure)

Les critères suivants servent uniquement de cadre d'observation pour les futures phases de test sur la configuration matérielle de référence (et configurations Windows comparables), dans des conditions reproductibles. Aucun quota, budget ou chiffre de performance n'est figé avant mesure réelle (`Phase 1` verrouillée / non démarrée) :

- **Densité urbaine (I-004) :** observer la densité des bâtiments, la complexité géométrique, la précision/coût des collisions, la répétition maîtrisée des éléments modulaires ou secondaires, et le coût de génération/préparation sur `D-013` (`1 000 m × 1 000 m`, `EPSG:2154`), en distinguant géométrie réelle, adaptée et invention fictionnelle.
- **PNJ / Civils et circulation (I-005) :** observer la distinction entre entités proches et éloignées, les niveaux de simulation adaptés à la distance/visibilité, la fréquence de mise à jour des comportements et la cohérence de la circulation/navigation sans inventer de seuils arbitraires avant mesure.
- **Streaming spatial (I-006) :** observer le chargement et le déchargement des cellules, l'anticipation par préchargement, la continuité lors des transitions entre cellules et le comportement de secours en cas de retard de chargement ou de demi-tour rapide.

## Sobriété de production solo à 0 € (I-010 — Cadrage ouvert)

Cette section formalise une stratégie de cadrage pour limiter la charge de production en développement solo à budget initial `0 €` (`Phase 1` verrouillée / non démarrée ; aucun achat matériel ou logiciel imposé ; aucun téléchargement massif ; aucun projet ni import Unreal Engine 5). Elle constitue une règle de discipline de conception, **pas** une preuve de faisabilité technique, de capacité de production ni de performance matérielle.

### Hiérarchie par zones sur D-013 (`1 000 m × 1 000 m`, `EPSG:2154`)
- **Zone A :** repères emblématiques créés manuellement avec soin (bassin/monument de la place de la République et points d'ancrage majeurs), complétés par un kit modulaire réutilisable.
- **Zone B :** tissu urbain courant construit prioritairement par assemblage modulaire et réutilisation d'éléments existants, en évitant la multiplication d'actifs uniques.
- **Zone C :** volumes simplifiés et silhouettes d'arrière-plan pour structurer l'horizon et les limites de l'emprise `D-013` sans surinvestir en détail proche.

### Quatre familles d'actifs / ressources de production
1. **Données ouvertes exploitées sous conditions de licence :** référentiels et données géographiques/urbaines examinés selon leur licence propre (`Licence Ouverte Etalab 2.0` pour les sources IGN concernées, `ODbL 1.0` pour OpenStreetMap / sources sous ODbL, sans appliquer une licence unique à toutes les sources et en respectant leurs obligations d'attribution et de partage éventuelles).
2. **Actifs modulaires :** pièces, façades, gabarits ou composants réutilisables et combinables pour limiter le temps de création et la diversité des ressources chargées.
3. **Actifs héroïques manuels :** éléments emblématiques ou scènes clés nécessitant une création manuelle dédiée, réservés aux zones prioritaires.
4. **Éléments différés ou simplifiés :** détails secondaires, variantes lointaines ou systèmes non essentiels au socle maintenus simples ou reportés tant qu'une tranche verticale ne les justifie pas.

### Trois goulets d'étranglement à surveiller en solo
- **Charge humaine :** temps de modélisation, d'assemblage, de réglage et de vérification assumé par une seule personne ; tout périmètre excessif ou tout actif sur-mesure hors nécessité ralentit l'avancement.
- **Contraintes matérielles :** limites du poste de référence (`i5-12400F`, `16 Go` DDR4 à `2133 MT/s`, `RTX 3060 Ti 8 Go`, Windows 11 Pro) et des configurations Windows modestes ; aucun seuil de performance ni garantie de tenue matérielle n'est posé avant mesure réelle.
- **Licences et dépendances logicielles :** compatibilité des licences (dont la séparation stricte `Licence Ouverte Etalab 2.0` vs `ODbL 1.0`), obligations d'attribution ou de partage, et refus de toute dépendance payante obligatoire pour le mode solo.

`I-010` reste **ouverte** tant qu'aucune tranche verticale (`Phase 2`) n'a permis d'éprouver réellement la charge de production et ses limites.
