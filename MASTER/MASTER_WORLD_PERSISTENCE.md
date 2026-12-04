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

## Sauvegarde
Format versionné ; écriture aussi atomique que possible ; validation avant chargement ; gestion des fichiers absents, anciens, partiels ou corrompus ; migrations documentées ; conservation possible d'une sauvegarde précédente.

## Cycle
Événement → décision de persistance → mise à jour logique → sauvegarde contrôlée → fermeture → rechargement → validation de version → restauration → application à la cellule active.

## Tests
Sauvegarder/recharger chaque état persistant ; décharger/recharger sans perte ; vérifier absence de doublons ; tester interruption et données invalides ; tester migration de schéma ; vérifier que les états temporaires ne gonflent pas les sauvegardes.

Aucun système de sauvegarde n'est implémenté à ce stade.