[Sommaire](README.md) · [Le projet](projet.md) · [Les études visuelles](etudes.md) · [English](methode.en.md)

# De Praxora à Adelarts · Comment je pilote le travail avec l’IA

À un moment, je n’arrivais plus à suivre mes propres idées. Je pouvais commencer la journée avec une priorité claire, ouvrir le dernier dessin produit par Adelarts et trouver trois autres choses à essayer. Par peur d’en oublier une, j’en parlais tout de suite à Claude.

Claude me conseillait sur la manière de les réaliser. Mais en lui soumettant chaque idée à mesure qu’elle me venait, je donnais parfois à une réflexion à voix haute le poids d’une consigne. À force de changer de direction, je perdais de vue ce qu’on cherchait à vérifier au départ.

C’est pour ça que j’ai fait entrer ChatGPT dans le pilotage d’Adelarts. **J’avais besoin de pouvoir garder une idée sans en faire la prochaine priorité du projet.**

## Ce que j’ai appris sur Praxora

Sur [Praxora](https://github.com/romainPerso/praxora-public/blob/main/methode/travailler-avec-l-ia.md), je travaillais déjà avec Claude sur l’architecture, le développement et les tests. Les tickets, le registre des décisions et le journal de session me permettaient de retrouver ce qu’on avait décidé et pourquoi. Pour les audits importants, je demandais aussi un second avis à ChatGPT.

J’ai repris ces habitudes sur Adelarts. Je savais retrouver une décision passée, mais il me restait à faire le tri entre toutes les décisions possibles. Quand plusieurs améliorations attendaient déjà mon avis, fallait-il vraiment en lancer une de plus ?

## Qui garde le fil du projet ?

J’ai confié à ChatGPT un rôle de **Product Manager**. Avant chaque session, il reprend le dernier bilan, les questions ouvertes et les idées mises de côté. Il me recommande une priorité et m’explique ce qu’on devrait pouvoir décider à la fin de la session. Je peux discuter cette proposition avant de m’engager.

**Claude, dans le rôle de Lead Developer**, choisit la manière d’aborder le problème. Il peut contester une piste, proposer une expérience plus simple ou signaler qu’on s’éloigne de l’objectif. Il réalise les essais et documente aussi ce qui n’a pas fonctionné.

**Je garde la direction du produit et le jugement artistique.** Je valide l’objectif, j’essaie les outils et je compare les dessins. C’est à moi de décider si une amélioration mérite le travail supplémentaire qu’elle demandera à la personne qui peint.

## Que devient une idée en cours de route ?

```mermaid
flowchart TD
    A["Je propose une idée"] --> B{"Aide-t-elle à répondre à la question en cours ?"}
    B -->|Oui| C["Claude évalue son intérêt pour l’essai"]
    B -->|Non| D["L’idée rejoint le carnet"]
    C --> E["Je juge le résultat de la session"]
    D --> E
    E --> F["Au bilan, ChatGPT revoit les priorités et les idées en attente"]
    F --> G["Je choisis la prochaine priorité"]
```

Le changement que j’apprécie le plus, c’est de pouvoir à nouveau réfléchir à voix haute. Je sais où retrouver mes idées et je peux terminer la comparaison que j’ai sous les yeux. Une session peut aussi se conclure par la décision de garder l’existant.

## Le cas de la bouche du chat

| Image d’origine | Sans calque de finition | Avec calque de finition |
|:---:|:---:|:---:|
| ![Chat tigré, bouche dessinée sous le nez](visuels/chat-source.jpg) | ![Le nez reste visible mais la bouche se confond avec le pelage](visuels/chat-sans.jpg) | ![Un trait redessine la bouche et les yeux retrouvent leurs reflets](visuels/chat-avec.jpg) |

*Regardez juste sous le nez. Au centre, la bouche a disparu. À droite, un seul trait suffit à la redessiner. Les deux versions utilisent le même découpage et la même palette.*

Avant d’essayer ce calque, on cherchait à savoir si des repères plus compacts permettaient de conserver davantage de détails. Claude avait préparé deux versions de quatre dessins. Sur neuf des douze agrandissements, j’ai préféré la plus détaillée. Les plis d’un vêtement, par exemple, étaient plus précis.

En faisant le bilan avec ChatGPT, je suis revenu à ce qui m’avait gêné dès le début. **Le chat n’avait toujours pas de bouche reconnaissable.** Cette variante aurait demandé au peintre de remplir 127 zones supplémentaires sur les quatre dessins, sans avoir résolu ce problème.

J’ai gardé le découpage existant. Pour la session suivante, on a ressorti un outil qui attendait encore mon avis, le calque de finition. Cette fois, la question était précise. Quelques traits posés à la fin suffiraient-ils à retrouver l’expression du chat ?

À l’écran, oui. J’ai aussitôt eu une nouvelle idée pour mieux fondre ces traits dans la fourrure. On l’a notée. **La prochaine séance servira d’abord à voir si je peux obtenir le résultat voulu avec l’éditeur dont je dispose déjà.**

---

Suite → [Les études visuelles](etudes.md)
