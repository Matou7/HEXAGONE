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

## Convention d'identifiants stables (I-007 — Stratégie A retenue)

### Cinq exigences fondatrices
- **Origine :** distinguer explicitement une entité issue du monde préparé/généré d'une entité créée dynamiquement en cours de partie, sans encoder de coordonnées ni de zone mutable.
- **Identifiant propre et unicité :** chaque entité persistante possède un identifiant propre, unique dans son espace d'origine et obligatoirement unique au sein du périmètre de sauvegarde (y compris pour les ressources locales dont l'état change durablement). L'origine seule ne suffit pas à garantir l'unicité.
- **Stabilité :** l'identifiant reste inchangé pendant toute la durée de vie persistante de l'entité, à travers les déplacements, changements de cellule ou de zone, sauvegardes, fermetures et rechargements.
- **Collisions :** toute collision d'identifiant (au chargement, à l'instanciation ou lors d'une fusion/migration) doit être détectée et traitée par rejet, quarantaine ou signalement explicite, jamais par écrasement silencieux d'état existant.
- **Migrations :** l'évolution des formats ou schémas de sauvegarde doit conserver les identités historiques existantes, s'appuyer sur une table de correspondance explicite si un renommage ou une refonte est inévitable, et éviter toute création de doublons ou perte d'identité.

### Trois règles supplémentaires
1. **Espace de création :** prévoir un mécanisme empêchant deux producteurs indépendants (deux générateurs, deux passes de préparation ou deux sessions/instances) de produire le même identifiant dans un même espace.
2. **Suppression :** un identifiant supprimé ne doit pas être réattribué par simple réinitialisation d'un compteur ou recyclage naïf afin d'éviter toute confusion avec un état passé ou une référence orpheline.
3. **Références :** les relations ou dépendances entre entités persistantes doivent référencer leurs identifiants stables, jamais leur position spatiale, leur index de tableau ni leur ordre de chargement.

### Comparaison synthétique des stratégies (A, B et C)

| Critère | Stratégie A — Identifiant opaque structuré par origine (retenue) | Stratégie B — Identifiant séquentiel ou contextuel | Stratégie C — Format technique figé dès maintenant (UUID/GUID moteur) |
|---|---|---|---
| **Principe** | Distingue l'origine (monde préparé vs création en partie) et porte un identifiant unique propre, sans géographie | Identifiant incrémental ou lié à la zone/cellule courante | Imposer dès aujourd'hui un format technique précis (UUID/GUID ou type moteur) |
| **Unicité & collisions** | Bonne base avec règles d'espace de création et détection/quarantaine des doublons | Exposée aux collisions lors de réinitialisations, fusions ou changements de zone | Unicité élevée sur le papier, mais couplage prématuré au format choisi |
| **Stabilité & migrations** | Robuste face aux déplacements, découpages spatiaux et migrations documentées | Fragile si le découpage spatial ou la numérotation évolue | Dépendante du choix d'implémentation et de sérialisation retenu plus tard |
| **Statut** | **Retenue comme convention de principe** ; format technique concret laissé ouvert | Écartée | Reportée (aucun UUID/GUID obligatoire ni choix Unreal imposé) |

Le format technique concret (codage, structure exacte, sérialisation) reste ouvert et ne sera arrêté qu'après validation des contraintes d'outillage et de moteur (`Phase 1` verrouillée / non démarrée).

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
