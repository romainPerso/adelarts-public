[Sommaire](README.md) · [Le projet](projet.md) · [Le travail avec l’IA](methode.md) · [English](etudes.en.md)

# Des premiers essais à la conception du patron

Je développe en Python le moteur qui transforme l’illustration en patron PDF. Avant de décider quels contours simplifier, j’ai voulu comprendre ce que l’analyse d’image pouvait nous apprendre sur le sujet.

## Que faut-il préserver dans une image ?

Dès les premiers essais, j’ai utilisé l’IA pour explorer deux questions. Quels éléments se détachent du fond ? Quels détails risquent de changer l’expression du personnage s’ils disparaissent ?

| Illustration | Profondeur estimée | Zones d’attention |
|:---:|:---:|:---:|
| ![Personnage en veste bleue dans une rue éclairée](visuels/portrait.jpg) | ![La silhouette claire se détache de la rue](visuels/profondeur.jpg) | ![Le visage, les yeux et la bouche se distinguent dans la silhouette](visuels/attention.jpg) |

La vue du milieu sépare bien le personnage de la rue. À l’intérieur de la capuche, tout est blanc. La vue de droite fait ressortir les yeux et la bouche. **La profondeur seule ne dit pas ce qui mérite de rester visible.** Ces vues d’étude m’ont aidé à préciser les critères de revue des patrons.

## Deux décisions prises en revue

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

---

[Sommaire](README.md) · [Le travail avec l’IA](methode.md)
