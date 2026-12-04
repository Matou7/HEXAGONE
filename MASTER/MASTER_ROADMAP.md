# MASTER_ROADMAP — Feuille de route

Les phases sont des portes de validation, pas des dates promises.

## Phase 0 — Cadrage
Clarifier piliers, périmètre, critères de réussite et risques. **Sortie :** périmètre pilote approuvé.

## Phase 1 — Faisabilité
Choisir une version stable d'Unreal, créer un vrai projet depuis l'éditeur, construire une scène grise de République et mesurer mémoire, fréquence d'images et chargement. **Sortie :** projet ouvrable, scène traversable, mesures reproductibles.

## Phase 2 — Tranche verticale
Déplacement, caméra, interaction minimale, petite zone cohérente et sauvegarde/rechargement d'un état. **Sortie :** courte expérience jouable testée de bout en bout.

## Phase 3 — Monde pilote
Étendre progressivement vers le canal Saint-Martin ; stabiliser géographie, routes, points d'intérêt et transitions ; simuler un monde limité mais crédible. **Sortie :** zone continue, stable et mesurée.

## Phase 4 — Production solo
Étendre systèmes et contenu selon les priorités ; outillage et validation ; optimiser à partir de mesures. **Sortie :** périmètre solo complet et testable.

## Phase 5 — Validation solo
Régression, sauvegardes, performances, stabilité et expérience. **Sortie :** solo validé sur critères explicites.

## Plus tard
Évaluer le multijoueur seulement après validation du solo. Aucun réseau dans le socle initial.
## Cadrage actif — D-013 (Phase 0 ouverte, Phase 1 non démarrée)

- **Référence active (D-013 — Option 2 / Variante B)** : centre X = 653 332 m, Y = 6 863 241 m (EPSG:2154), bornes X = [652 832 ; 653 832], Y = [6 862 741 ; 6 863 741], emprise 1 000 m x 1 000 m (D-012 marquée Remplacée).
- **État des issues** : I-002 résolue sur définition géométrique et documentaire (précision absolue du géoréférencement non certifiée) ; I-003 ouverte (audit dans l'ordre officiel BD ORTHO → BD TOPO → LiDAR HD → OSM sur le carré D-013, avec la géodésie en contrôle transversal ; RGE ALTI en complément éventuel).
- **Garde-fous** : aucun téléchargement sans autorisation explicite, aucune modélisation, aucun import Unreal Engine, Phase 1 non démarrée.
