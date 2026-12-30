# Adelarts · De l’image au pinceau

**Romain Moussac** · Développeur full-stack senior, spécialisé en front-end · [English](README.en.md) · [Mon parcours et Praxora](https://github.com/romainPerso/praxora-public)

## Comment fonctionne la peinture par numéros ?

On commence avec un dessin à imprimer, le **patron**. Des contours le divisent en zones. À chaque numéro correspond une teinte dans le **nuancier**, la liste des couleurs à préparer avant de peindre.

Sur ce portrait, on peut commencer par le **14**. On prend le blond indiqué dans le nuancier et on remplit toutes les zones portant ce numéro. On passe ensuite au **13** pour la peau. Peu à peu, les numéros disparaissent sous la peinture et le visage prend forme.

| Patron à imprimer · détail | Aperçu des couleurs |
|:---:|:---:|
| ![Le front porte le numéro 13 et la frange le 14](visuels/zoom1.png) | ![Le même visage avec la frange blonde et les yeux turquoise](visuels/zoom2.png) |

[Voir le patron A4 entier](visuels/page1.png) · [Voir l’aperçu complet en 24 couleurs](visuels/page2.png)

## Quel patron ai-je envie de proposer avec Adelarts ?

Je veux que la personne qui choisit une illustration puisse en faire un tableau qu’elle reconnaîtra avec plaisir, avec les peintures dont elle dispose et le temps qu’elle souhaite y consacrer. Pour concevoir le patron, je dois répondre à trois questions.

### Peut-on le peindre confortablement ?

Sur un écran, on peut agrandir un œil autant qu’on veut. Sur une feuille A4, il faut faire tenir le blanc de l’œil, l’iris et la pupille dans quelques millimètres. Chaque zone doit être facile à retrouver, assez large pour y poser la pointe du pinceau et séparée de sa voisine par un contour lisible.

Sur le patron ci-dessus, cherchez le petit **1 bleu** près de la bouche. Il désigne la fine bande blanche du sourire. Faute de place, le numéro est déporté et un trait le relie à sa zone. On suit ce trait sans difficulté une fois. Si le geste se répète des dizaines de fois, on passe une partie de la séance à déchiffrer le dessin.

### À quoi tient la ressemblance avec l’original ?

Élargir les petites zones ou les regrouper facilite la peinture. Mais que se passe-t-il si la bande blanche du sourire disparaît ? Quelques coups de pinceau en moins peuvent suffire à changer l’expression du personnage.

À l’inverse, peindre séparément chaque petite variation de bleu dans un ciel peut demander beaucoup de patience pour une différence à peine visible une fois le tableau accroché. **Je préfère réserver les gestes les plus précis aux détails qui font qu’on reconnaît le sujet.**

### Combien de pots faut-il prévoir ?

Chaque teinte supplémentaire peut demander l’achat d’un pot ou la préparation d’un mélange. Si ce mélange sert à plusieurs endroits du tableau, il faut aussi en préparer assez ou savoir le reproduire à la séance suivante. Tout le monde n’a pas une étagère entière de peintures à disposition.

Une palette courte limite ces préparatifs. Elle oblige aussi à choisir quelles nuances conserver. Sur [l’illustration entière](visuels/page2.png), je peux accepter de perdre une nuance de vert sur la brochette. Si le blond des cheveux se confond avec la peau, c’est la forme du visage qui change.

**Le nombre de couleurs et la difficulté du dessin sont deux choses différentes.** Un ciel en six grandes bandes de couleur peut être plus facile à peindre qu’un feuillage composé de cent petites zones avec seulement deux verts.

## Donner le choix avant d’imprimer

À terme, je souhaite réunir dans un même PDF plusieurs versions d’une illustration, chacune avec son aperçu et son nuancier. On pourrait par exemple comparer une version à **24 couleurs** et une autre à **36**, voir ce que les douze teintes supplémentaires apportent au portrait, puis décider si le résultat justifie de préparer davantage de teintes.

Pour faire ce choix, il faut aussi voir le patron à sa taille d’impression. L’aperçu montre ce qu’on peut espérer obtenir. Le patron révèle le travail que cela représente.

## Des premiers essais à la conception du patron

Je développe en Python le moteur qui transforme l’illustration en patron PDF. Avant de décider quels contours simplifier, j’ai voulu comprendre ce que l’analyse d’image pouvait nous apprendre sur le sujet.

### Que faut-il préserver dans une image ?

Dès les premiers essais, j’ai utilisé l’IA pour explorer deux questions. Quels éléments se détachent du fond ? Quels détails risquent de changer l’expression du personnage s’ils disparaissent ?

| Illustration | Profondeur estimée | Zones d’attention |
|:---:|:---:|:---:|
| ![Personnage en veste bleue dans une rue éclairée](visuels/portrait.jpg) | ![La silhouette claire se détache de la rue](visuels/profondeur.jpg) | ![Le visage, les yeux et la bouche se distinguent dans la silhouette](visuels/attention.jpg) |

La vue du milieu sépare bien le personnage de la rue. À l’intérieur de la capuche, tout est blanc. La vue de droite fait ressortir les yeux et la bouche. **La profondeur seule ne dit pas ce qui mérite de rester visible.** Ces vues d’étude m’ont aidé à préciser les critères de revue des patrons.

## Comment je travaille avec l’IA

Je fixe l’objectif et je choisis les exemples qui permettront de juger le résultat. Je confie l’implémentation et les tests à un assistant de développement. Je sollicite un second assistant pour critiquer les résultats et relever les incohérences. Je compare les variantes et je décide de ce qui sera intégré.

```mermaid
flowchart TD
    A["Je définis le résultat attendu"] --> B["Développement et essais assistés par IA"]
    B --> C["Je confronte les rendus aux mesures avec un second avis"]
    C --> D{"Le gain est-il visible et utile ?"}
    D -->|Oui| E["Je valide la modification"]
    D -->|Défaut à corriger| F["Reproduction et test de non-régression"]
    F --> C
    D -->|Gain insuffisant| G["Je garde la version précédente"]
```

## Trois décisions prises en revue

### 1 · Retrouver le blond sans ajouter de peinture

Revenons au portrait du début. Au centre, la frange du personnage de droite se confond avec le front. J’ai demandé de rétablir la séparation en gardant la limite de 24 couleurs.

![Illustration initiale, première version puis version corrigée](visuels/palette.jpg)

*À droite, le blond revient. En contrepartie, la brochette à gauche perd une nuance de vert. Les deux patrons comptent 301 zones.*

Sur un autre portrait, la revue assistée par IA a révélé un doublon dans la palette. J’ai demandé de le reproduire et de vérifier la correction par un test de non-régression. Le patron est passé de 23 à 24 couleurs distinctes. Le blond restait imparfait. Il fallait donc juger séparément la conformité de la palette et la ressemblance du portrait.

### 2 · Abandonner ma préférence pour les minuscules

Je pensais que les minuscules prendraient moins de place. Nous avons comparé trois jeux de repères sur les mêmes **3 736 zones de huit dessins A4**.

![Comparaison des nombres, des capitales et des minuscules sur les patrons et dans les légendes](visuels/reperes.jpg)

| Repères testés | Renvois extérieurs | Repères intérieurs atteignant la hauteur cible |
|---|---:|---:|
| Nombres de 1 à 24 | 95 | 2 071 |
| Chiffres et minuscules | **23** | 2 043 |
| Chiffres, capitales et signes | 27 | **2 420** |

J’ai retenu les capitales pour la suite des essais. Par rapport aux minuscules, quatre renvois supplémentaires permettent à 377 repères de plus d’atteindre la hauteur cible. La lisibilité sur papier reste à vérifier.

### 3 · Refuser 127 zones supplémentaires

Sur quatre dessins comparés à l’aveugle, j’ai préféré la version plus détaillée sur neuf des douze agrandissements. À l’échelle de la page, les deux versions me semblaient équivalentes.

Les renvois extérieurs passaient de 14 à 32. Les plis d’un vêtement gagnaient en précision et la bouche du chat restait difficile à distinguer. **J’ai conservé le découpage existant.** J’aurais accepté davantage de gestes pour retrouver une expression.

## L’épreuve du pinceau

En attendant de tester les impressions Adelarts, j’ai repris mes pinceaux sur une page d’un livre du commerce. Après deux couches, le jaune laissait encore voir les numéros. Le blanc les masquait mieux. Pour les prochains essais, je veux vérifier à la fois si le repère se lit avant de peindre et s’il disparaît une fois la peinture sèche.

**Décembre 2026 · Prototype en développement.** Les aperçus couleur sont numériques. La validation sur imprimante domestique et les essais de peinture sur les patrons Adelarts restent à faire.
