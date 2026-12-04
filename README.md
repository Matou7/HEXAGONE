# HEXAGONE

**Jeu d'action-aventure en monde ouvert — socle documentaire**

HEXAGONE est un projet original de jeu solo à la troisième personne, situé dans un Paris reconnaissable mais fictionnalisé et adapté aux besoins du jeu. La première cible est le PC Windows. Le projet privilégie la liberté d'action, les interactions ayant des conséquences, la crédibilité du monde et la cohérence de l'immersion avant la seule fidélité visuelle.

> **État réel :** conception et documentation uniquement. Aucun projet Unreal Engine opérationnel, aucune mécanique jouable et aucun contenu de production ne sont déclarés comme existants.

## Reprise par une autre IA (protocole obligatoire)
Le projet est conçu pour être transmissible sans dépendre de la mémoire d'un assistant.

**Toute IA entrante doit commencer par :**
1. [Lire le point d'entrée inter-IA](MASTER/AI_START_HERE.md).
2. Lire le [guide de reprise](MASTER/MASTER_HANDOFF.md).
3. Vérifier branche, commit et état réel avant toute modification.

Le dépôt contient les décisions et l'état versionnés. Il ne donne pas automatiquement accès aux fichiers locaux, logiciels installés, comptes ou conversations privées.

## Décisions de départ

- Solo au lancement. Aucun réseau ni multijoueur avant validation complète du solo.
- Budget initial visé : 0 €. Aucun serveur ou service infonuagique payant requis pour le mode solo.
- Moteur envisagé : Unreal Engine 5 ; version exacte à choisir avant la création du projet.
- C++ pour les fondations structurantes ; Blueprints pour l'assemblage et le prototypage.
- Blender pour la création d'éléments 3D.
- Paris et sa région comme référence, sans chercher à reproduire toute la France dès le départ.
- Secteur pilote : place de la République, avec extension progressive vers le canal Saint-Martin.
- Géographie préparée et cohérente : pas de régénération aléatoire du quartier à chaque approche.
- Données géographiques ouvertes possibles, sous réserve de leurs licences et obligations d'attribution.

## Démarrage (présentation rapide)
1. Lire `MASTER/AI_START_HERE.md` puis `MASTER/MASTER_HANDOFF.md`.
2. Lire `MASTER/MASTER_CONTEXT.md` et `MASTER/MASTER_STATUS.md`.
3. Consulter `MASTER/MASTER_DECISIONS.md` avant de remettre en cause une décision.
4. Consulter l'architecture et les documents techniques pertinents avant toute proposition d'implémentation.

## Structure

- `MASTER/` : références centrales, décisions et transmission inter-IA.
- `Docs/GAME_DESIGN/` : conception générale et expérience.
- `Docs/TECHNICAL/` : architecture et choix techniques.
- `Docs/GAMEPLAY/` : systèmes et interactions.
- `Docs/WORLD/` : géographie, génération, streaming et persistance.
- `Docs/PERFORMANCE/` : budgets et mesures.
- `Tests/` : stratégie de validation.
- `Tools/` : outils et procédures de production.
- `.github/` : modèles de contribution et contrôles documentaires.

## Règles de vérité

Les statuts **NON COMMENCÉ**, **CONCEPTION**, **EN COURS**, **DÉVELOPPÉ**, **COMPILÉ**, **TESTÉ**, **VALIDÉ** et **BLOQUÉ** ne sont pas interchangeables. Une compilation, un test ou une validation ne peut être déclaré que si une preuve est consignée : révision, date, environnement, version, commande et résultat.

## Contributions

Toute modification substantielle doit être proposée dans une branche dédiée et documentée. La branche principale reste la référence stable. Ne jamais intégrer une modification risquée sans examen de ses effets sur les systèmes dépendants.

## Licence

Aucune licence globale du projet n'est encore choisie. Ne pas supposer que le contenu est libre de réutilisation. Toute donnée ou ressource tierce doit conserver sa provenance et ses conditions d'utilisation.
## État documentaire actualisé (référence D-013 active)

- Point d'entrée IA : MASTER/AI_START_HERE.md et MASTER/MASTER_HANDOFF.md.
- Référence active D-013 (Option 2 / Variante B ; D-012 marquée Remplacée) : centre X = 653 332 m, Y = 6 863 241 m (EPSG:2154), bornes X = [652 832 ; 653 832], Y = [6 862 741 ; 6 863 741], emprise 1 000 m x 1 000 m.
- I-002 résolue sur définition géométrique et documentaire (précision absolue du géoréférencement non certifiée) ; I-003 ouverte ; Phase 0 ouverte ; Phase 1 non démarrée ; aucun téléchargement ni import Unreal Engine.
