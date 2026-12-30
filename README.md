# Adelarts · De l’image au pinceau

**Romain Moussac** · Développeur full-stack senior, spécialisé en front-end · [English](README.en.md) · [Mon parcours et Praxora](https://github.com/romainPerso/praxora-public)

Je conçois un moteur qui transforme une image en patron de peinture par numéro. Pour chaque zone, il faut préserver une couleur utile, laisser la place au pinceau et imprimer un repère que le peintre pourra lire puis recouvrir.

Sur le portrait ci-dessous, le moteur avait attribué la même peinture aux cheveux blonds et au front. **J’ai demandé de retrouver la séparation sans ajouter de couleur ni dessiner un trait pour masquer le défaut.**

![De gauche à droite, illustration source, cheveux confondus avec le front, puis blond rétabli avec la même limite de couleurs](visuels/palette.jpg)

*Essai A4, sans calque de finition. Regardez la frange du personnage de droite, puis la brochette verte à gauche. Le blond revient au prix d’une nuance de vert. Les deux versions comptent 24 couleurs et 301 zones.*

## Comment je pilote le travail avec deux assistants IA

Je définis le problème, les contraintes et la façon de juger le résultat. Claude Code prend en charge l’implémentation et les tests locaux. J’utilise ChatGPT pour préparer les arbitrages et examiner les résultats avec un second regard. Je décide des changements que j’accepte avant la fusion.

```mermaid
flowchart TD
    A["Je fixe un objectif observable"] --> B["Claude Code produit des variantes et des tests"]
    B --> C["Je compare les rendus et examine les mesures avec ChatGPT"]
    C --> D{"Le résultat est-il convaincant ?"}
    D -->|Défaut identifié| E["Claude Code reproduit le défaut et teste la correction"]
    E --> C
    D -->|Oui| F["Je valide le changement et ses limites"]
    D -->|Gain insuffisant| G["Je conserve la version précédente"]
```

**Un défaut découvert pendant la revue.** Sur un autre portrait, deux des trois couleurs réservées avaient les mêmes valeurs RVB. ChatGPT a relevé le doublon. J’ai demandé à Claude Code de vérifier s’il s’agissait d’un simple arrondi. Il a reproduit le défaut sur une zone rayée dont la couleur moyenne était sélectionnée deux fois, puis ajouté un test de non-régression. Le portrait est passé de 23 à 24 couleurs distinctes. Le blond restait imparfait, ce qui a permis de distinguer deux problèmes jusque-là confondus.

## Une décision d’ergonomie qui a changé mon avis

Je pensais que les minuscules laisseraient plus de place dans les petites zones. Nous avons comparé trois jeux de repères sur les mêmes **3 736 zones de huit dessins A4**. Un repère extérieur oblige à suivre un trait jusqu’à la zone à peindre.

| Repères testés | Repères extérieurs | Repères intérieurs atteignant le seuil de hauteur de 1,8 mm dans le calcul |
|---|---:|---:|
| Nombres de 1 à 24 | 95 | 2 071 |
| Chiffres et minuscules | 23 | 2 043 |
| Chiffres, capitales, + et # | **27** | **2 420** |

Les minuscules ne gagnaient que quatre placements sur les capitales. Les capitales permettaient à 377 repères supplémentaires d’atteindre le seuil de hauteur. J’ai retenu ce répertoire pour la suite des essais.

[Voir la planche comparative en grand](visuels/reperes.jpg)

![Extraits de patron et légendes. Nombres à gauche, capitales au centre et minuscules à droite](visuels/reperes.jpg)

*La hauteur est un indicateur géométrique. La lecture sur papier reste à tester. Les captures montrent des prototypes.*

### Pourquoi j’ai écarté 127 zones supplémentaires

Les signes plus étroits permettaient aussi de modifier le découpage. Sur quatre dessins, j’ai comparé les deux versions sans connaître leur identité. Sur les images entières, je les ai jugées équivalentes. Sur douze détails agrandis, j’ai préféré neuf fois la version plus dense.

Pourtant, les repères extérieurs passaient de 14 à 32. Les plis d’un vêtement gagnaient en précision, mais la bouche du chat restait difficile à distinguer. **J’ai gardé le découpage existant.** J’aurais accepté davantage de gestes pour retrouver une expression.

## Du traitement d’image au PDF

```mermaid
flowchart TD
    A["Image source"] --> B["Repérage du sujet et des détails importants"]
    B --> C["Réduction de la palette"]
    C --> D["Découpage des zones et tracé vectoriel"]
    D --> E["Placement des repères et contrôles à taille réelle"]
    E --> F["Patron et guide PDF"]
    D --> G["Calque de finition facultatif"]
```

Le moteur en Python associe analyse visuelle, calcul des couleurs en OKLab et géométrie vectorielle. Je vérifie aussi le résultat hors écran. Lors d’un premier essai sur une page commerciale, j’ai pu peindre une bande d’environ 0,8 mm au pinceau n° 2. Le jaune laissait transparaître les repères après deux couches. Ces observations orientent les essais d’impression sur nos propres patrons.

**État du projet · décembre 2026.** Développement en cours. Les 24 signes sont retenus pour expérimentation. Leur généralisation aux PDF et le calibrage sur imprimante domestique restent à valider. Le code du moteur reste privé.
