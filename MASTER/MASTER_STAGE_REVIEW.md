# MASTER_STAGE_REVIEW — Bilan et orientation stratégique de fin de palier

## Objectif

À chaque fin de palier, HEXAGONE doit faire l'objet de deux travaux distincts :
1. établir ce qui a réellement été accompli et validé ;
2. réfléchir à la meilleure suite possible avant d'engager le prochain palier.

Le rapport ne doit jamais être une simple liste de tâches terminées. Il doit aider le propriétaire à prendre une décision éclairée.

## A. Bilan factuel

Présenter :
- l'objectif initial et les critères d'acceptation ;
- les livrables réellement présents dans le dépôt ;
- les fonctionnalités développées, compilées, testées et validées, en distinguant chaque état ;
- les preuves : commit, date, environnement, versions, commandes/procédures, résultats ;
- les écarts entre le plan et le résultat ;
- les limites, bugs, dettes techniques, risques et inconnues ;
- le statut réel du palier : validé, partiellement validé ou non validé.

Si le palier n'est pas validé, expliquer les corrections nécessaires. Ne pas faire comme si la suite normale pouvait commencer sans examiner les blocages.

## B. Construire plusieurs scénarios pour la suite

Présenter au moins trois pistes distinctes et crédibles lorsque cela est pertinent. Elles peuvent être, par exemple :
- consolider et fiabiliser ce qui vient d'être construit ;
- élargir le périmètre ou ajouter une capacité ;
- explorer une approche technique alternative ou réduire un risque majeur.

Ces exemples ne sont pas des options automatiques : les pistes doivent découler du résultat réel du palier.

Pour chaque piste, préciser :
1. **Idée :** ce qu'on ferait concrètement.
2. **Objectif :** quel problème ou besoin elle résout.
3. **Avantages :** bénéfices mesurables ou attendus.
4. **Coût :** temps, complexité, ressources, stockage, matériel ou argent.
5. **Risques :** difficultés, régressions et dépendances.
6. **Effet sur les fondations :** ce qu'il faut préserver, modifier ou refaire.
7. **Critères de réussite :** comment savoir que cette piste a fonctionné.
8. **Quand la choisir :** conditions qui la rendent pertinente.

Si moins de trois options sont réellement viables, le dire clairement plutôt que d'inventer des alternatives artificielles.

## C. Recommandation de l'IA

Après comparaison, choisir une seule recommandation principale et expliquer :
- pourquoi elle correspond le mieux à la vision d'HEXAGONE ;
- pourquoi elle est adaptée au niveau actuel du projet ;
- pourquoi son rapport bénéfices / coûts / risques est meilleur maintenant ;
- pourquoi les autres options sont moins prioritaires ;
- quelles nouvelles informations pourraient changer ce choix.

La recommandation doit être claire, concrète et assumée. Éviter les conclusions vagues du type « tout dépend ».

## D. Décision du propriétaire

Terminer par une proposition explicite :
- **Recommandation :** piste privilégiée par l'IA.
- **Décision à prendre :** accord, refus ou demande de modification.
- **Périmètre du prochain palier :** uniquement après accord du propriétaire.
- **Conditions préalables :** corrections, achats éventuels, accès ou validations nécessaires.

L'IA conseille ; le propriétaire décide. Ne jamais démarrer une étape engageante au seul motif que l'IA l'a recommandée.

## E. Mise à jour documentaire

À la clôture :
- mettre à jour `MASTER_STATUS.md` ;
- ajouter toute décision approuvée dans `MASTER_DECISIONS.md` ;
- ajuster `MASTER_ROADMAP.md` si la suite change ;
- enregistrer les risques dans `MASTER_ISSUES.md` ;
- mettre à jour les documents techniques concernés ;
- compléter `AI_HANDOFF_REPORT_TEMPLATE.md` pour permettre la reprise par une autre IA.

## Format court à afficher au propriétaire

### Palier X — Bilan
- Résultat :
- Preuves :
- Limites restantes :
- Statut :

### Pour la suite — pistes étudiées
1. Option A — bénéfices / coûts / risques.
2. Option B — bénéfices / coûts / risques.
3. Option C — bénéfices / coûts / risques.

### Mon choix recommandé
Une option clairement nommée, avec une justification concrète.

### Décision attendue
Ce qui doit être approuvé avant de continuer.

## Règle de qualité

Une bonne recommandation n'est pas nécessairement la plus ambitieuse. Elle doit être celle qui fait progresser HEXAGONE de façon cohérente, vérifiable et soutenable, en protégeant les fondations déjà acquises.