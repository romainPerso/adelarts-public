[Sommaire](README.md) · [Le projet](projet.md) · [Le travail avec l’IA](methode.md) · [English](etudes.en.md)

# Entre précision mathématique et justesse artistique

Quelle erreur dénature le plus un portrait ? Changer légèrement la couleur d’une grande partie du ciel ou effacer le petit trait qui relève le coin d’une bouche ?

Si je mesure la surface modifiée, le ciel l’emporte largement. Si je regarde le visage, c’est peut-être tout un sourire qui a disparu. **Le choix de ce que je mesure est déjà une décision artistique.**

C’est l’une des difficultés qui me plaisent le plus dans Adelarts. Pour développer le moteur en Python, je dois mettre des mots sur ce que je perçois intuitivement dans une image, puis chercher ce que le logiciel peut en vérifier.

## Comment traduire une expression en critères mesurables ?

Prenons ce personnage à capuche. Je veux conserver l’intensité de son regard et le sérieux de son expression. Qu’est-ce qui me donne cette impression ? Je regarde l’inclinaison des sourcils, le contraste des yeux et la courbe de la bouche.

Lors des premiers essais avec l’IA, j’ai exploré deux façons de lire cette illustration.

| Illustration | Profondeur estimée | Zones d’attention |
|:---:|:---:|:---:|
| ![Personnage en veste bleue dans une rue éclairée](visuels/portrait.jpg) | ![La silhouette claire se détache de la rue](visuels/profondeur.jpg) | ![Le visage, les yeux et la bouche se distinguent dans la silhouette](visuels/attention.jpg) |

La vue du milieu sépare bien le personnage de la rue. À l’intérieur de la capuche, tout est blanc. La vue de droite fait ressortir les yeux et la bouche. **La profondeur seule ne dit pas ce qui mérite de rester visible.** Ces vues d’étude m’ont aidé à préciser les critères de revue des patrons.

Je peux alors poser des questions plus précises. Une fois la palette réduite, l’iris se distingue-t-il encore de la pupille ? Quelle longueur de la ligne de la bouche retrouve-t-on dans le PDF ? Ces vérifications donnent des indices sur ce qui a changé. Je reviens ensuite au portrait entier, à sa taille d’impression. Est-ce que ce personnage me regarde toujours de la même façon ?

## Quand une règle utile efface un détail essentiel

Sur le [portrait du chat](methode.md#le-cas-de-la-bouche-du-chat), j’ai aminci les extrémités de la bouche pour que le trait se fonde dans la fourrure. Une règle conçue pour éviter les formes trop fines à peindre a fait disparaître presque toute ma retouche à l’exportation.

Il a fallu décider où appliquer cette règle. Je la garde pour les formes que le logiciel propose seul. Quand je dessine une pointe fine à la main, je veux la retrouver telle quelle dans le patron.

**La mesure m’a alors servi à protéger un choix artistique.** Le contrôle compare désormais le contour du PDF à mon tracé d’origine. C’est à moi de juger si la bouche paraît naturelle. Une fois ce choix fait, le logiciel peut vérifier qu’il l’a respecté.

## Deux autres arbitrages

### 1 · Retrouver le blond sans ajouter de peinture

Sur l’illustration de la [page d’accueil](README.md), deux teintes proches jouent des rôles très différents. Au centre, la frange du personnage de droite se confond avec le front. J’ai demandé de rétablir la séparation en gardant la limite de 24 couleurs.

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
