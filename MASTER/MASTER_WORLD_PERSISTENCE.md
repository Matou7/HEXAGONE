# MASTER_WORLD_PERSISTENCE — Persistance du monde

## Objectif
Conserver les changements importants à travers sauvegarde, fermeture, redémarrage et rechargement spatial, sans sérialiser chaque détail transitoire.

## Catégories
- Statique : géométrie et contenu de référence versionnés avec le jeu.
- Persistant : changements importants qui doivent survivre.
- Temporaire : animations, effets et états reconstruisibles.
- Dérivé : valeurs recalculables depuis des données fiables.

## Identifiants
Chaque entité persistante possède un identifiant stable, indépendant de son adresse mémoire, ordre de chargement ou cellule courante.

- **Identité découplée de la spatialisation :** l'identifiant d'une entité persistante ne doit pas encoder sa position géographique ni sa cellule ou zone courante ; une entité conserve son identité même si elle change de cellule ou de zone (`Zone A`, `Zone B`, `Zone C` de `D-010` ou grille `D-013` `1 000 m × 1 000 m` en `EPSG:2154`). Les zones et la grille organisent la localisation et le chargement, pas l'identité persistante.
- **Persistance sélective des ressources locales :** les éléments ou ressources locales (dont les ressources consommables / munitions ou objets de zone) ne sont persistés que si leur état peut réellement changer en jeu (consommation, destruction, réapparition, modification d'état durable) ; les éléments purement statiques ou transitoires ne sont pas sérialisés inutilement.

## Catégories d'état et séparation stricte
- **Statique :** géométrie de référence, bâti, trame viaire et données immuables versionnés avec le jeu.
- **Persistant :** changements d'état durables qui doivent survivre à la sauvegarde, la fermeture, le redémarrage et le rechargement spatial.
- **Temporaire :** animations, effets visuels/sonores, états de calcul éphémères ou comportements reconstruisibles.
- **Dérivé :** valeurs recalculables de manière déterministe depuis des données fiables ou l'état persistant.

## Cycle de vie d'un état persistant
1. **Création :** attribution d'un identifiant stable unique à l'apparition d'une entité ou d'un état durable pertinent.
2. **Modification :** mise à jour contrôlée de l'état logique suite à un événement validé (sans sérialiser chaque micro-variation temporaire).
3. **Sauvegarde :** écriture versionnée et aussi atomique que possible des seules données classées persistantes.
4. **Rechargement :** lecture, validation de version/intégrité et restauration de l'état vers les entités ou cellules concernées.
5. **Suppression :** retrait explicite et cohérent d'un état ou d'une entité devenue obsolète ou détruite de manière permanente, sans laisser de résidu fantôme ni de doublon.

## Sauvegarde
Format versionné ; écriture aussi atomique que possible ; validation avant chargement ; gestion des fichiers absents, anciens, partiels ou corrompus ; migrations documentées ; conservation possible d'une sauvegarde précédente.

- **Stratégie agnostique du moteur (I-008) :** conserver un schéma de sauvegarde explicitement versionné, vérifier l'intégrité/structure avant d'appliquer les données, écrire de façon aussi atomique que possible pour éviter les fichiers tronqués, prévoir des règles de migration documentées pour les anciens formats, et maintenir une sauvegarde précédente saine comme repli si la sauvegarde courante est absente, partielle ou corrompue.

## Cycle
Événement → décision de persistance → mise à jour logique → sauvegarde contrôlée → fermeture → rechargement → validation de version → restauration → application à la cellule active.

## Tests
Sauvegarder/recharger chaque état persistant ; décharger/recharger sans perte ; vérifier absence de doublons ; tester interruption et données invalides ; tester migration de schéma ; vérifier que les états temporaires ne gonflent pas les sauvegardes.

Aucun système de sauvegarde n'est implémenté à ce stade ; `I-007` et `I-008` restent **ouvertes** jusqu'à validation par des tests (`Phase 1` verrouillée / non démarrée).
