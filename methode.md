[Sommaire](README.md) · [Le projet](projet.md) · [Les études visuelles](etudes.md) · [English](methode.en.md)

# De Praxora à Adelarts · Comment je pilote le travail avec l’IA

Sur Adelarts, j’ai préféré la version la plus détaillée sur neuf des douze agrandissements que j’ai comparés. **J’ai pourtant choisi de garder la version la plus simple.** Pour comprendre cette décision, il faut revenir à une question que je me pose avant de lancer un développement. Qu’est-ce qui, une fois la feuille imprimée, vaudra vraiment le temps de la personne qui peint ?

## Ce que j’ai appris sur Praxora

Sur [Praxora](https://github.com/romainPerso/praxora-public/blob/main/methode/travailler-avec-l-ia.md), je travaillais déjà avec Claude sur les choix d’architecture, l’implémentation et les tests. Je gardais une trace des demandes dans des tickets, des décisions dans un registre et du travail réalisé dans un journal de session. Pour les audits importants, je sollicitais aussi ChatGPT afin de confronter deux lectures du même problème.

J’ai conservé ce cadre. Avec Adelarts, une difficulté supplémentaire est vite apparue. Je pouvais avoir plusieurs améliorations prêtes à essayer et manquer de temps pour les juger. Une bouche qui disparaît, une couleur qui manque ou un contour trop dur demandent chacun une comparaison visuelle. Pendant ce temps, chaque discussion fait naître de nouvelles idées.

J’ai donc fait intervenir ChatGPT plus tôt. **Le second avis ponctuel est devenu un travail régulier de préparation et de suivi du produit.**

## Trois rôles et une décision qui m’appartient

| Rôle | Responsabilité sur Adelarts |
|---|---|
| **Moi · Romain Moussac** | Je définis la direction du produit et les exigences artistiques. Je choisis la priorité, j’essaie les outils et je décide si le résultat mérite d’être retenu. |
| **ChatGPT · Product Manager** | Il relit le bilan précédent, propose une priorité, prépare les critères d’évaluation et signale les conclusions que les résultats ne permettent pas de tirer. |
| **Claude · Lead Developer** | Il choisit l’approche technique dans le cadre convenu, réalise les essais, teste les changements et documente les limites rencontrées. |

Je fais circuler les conclusions entre les deux assistants. Une fiche d’objectif précise la question à trancher. Le journal de session conserve ce qui a été fait. Le tableau de suivi distingue ce qui fonctionne techniquement, ce qui a été intégré et ce que j’ai effectivement validé.

## Comment se déroule une session ?

```mermaid
flowchart TD
    A["ChatGPT propose une priorité"] --> B["Je fixe l’objectif et les critères"]
    B --> C["Claude prépare les essais et les contrôles"]
    C --> D["Je compare les résultats"]
    D --> E["ChatGPT examine les écarts et les limites"]
    E --> F{"Ma décision"}
    F -->|Gain utile| G["Retenir la modification"]
    F -->|Doute précis| H["Demander une vérification"]
    H --> C
    F -->|Gain insuffisant| I["Conserver la version actuelle"]
    G --> J["Consigner la décision et clore la session"]
    I --> J
```

Je tiens à pouvoir dire « on pourrait essayer… » sans que cette phrase déclenche un développement. Par exemple, j’ai trouvé certains traits du museau d’un chat un peu trop contrastés. L’idée de les atténuer a été consignée. D’abord, je veux savoir si je peux corriger le dessin facilement avec l’éditeur existant.

## Pourquoi j’ai refusé les 127 zones supplémentaires

Sur quatre illustrations, Claude a préparé deux variantes que j’ai comparées sans connaître leur identité. Sur les gros plans, je préférais souvent le surcroît de précision des plis d’un vêtement. Sur les dessins entiers, je ne voyais plus d’avantage. Et le chat n’avait toujours pas de bouche reconnaissable.

En reprenant les résultats avec ChatGPT, j’ai mis ce gain en regard de l’effort demandé. La version plus détaillée ajoutait 127 zones à peindre au total. Le nombre de repères qu’il fallait suivre à l’aide d’un trait passait de 14 à 32. J’ai conservé le découpage existant et choisi d’évaluer une autre piste déjà disponible, le calque de finition.

C’est la partie du travail que j’aime le plus. Je peux partir d’une remarque toute simple, « il manque la bouche du chat », comparer deux réponses au même problème et revenir au dessin pour décider. Cette fois, quelques traits de finition ont rétabli la ligne de la bouche du personnage à capuche et redessiné le museau du chat. Il reste à éprouver ces gestes au pinceau.

---

Suite → [Les études visuelles](etudes.md)
