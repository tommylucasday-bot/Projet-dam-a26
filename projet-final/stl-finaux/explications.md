# Paramètres d'impression recommandés
## Qualité :
#### Hauteur de couche

| Paramètre                    | Valeur  | Unité |
|------------------------------|:-------:|:-----:|
| Hauteur de couche            | `0,2`   | mm    |
| Hauteur de première couche   | `0,2`   | mm    |
| Sous-couche couleur mélangée | ☐      |       |

#### Largeur d'extrusion

| Paramètre                    | Valeur  | Unité |
|------------------------------|:-------:|:-----:|
| Defaut                       | `0,42`  | mm    |
| Premiere couche              | `0,5`   | mm    |
| Remplissage premiere couche  | `0,5`   | mm    |
| Mur exterieur                | `0,42`  | mm    |
| Mur interieur                | `0,45`  | mm    |
| Surface superieure           | `0,42`  | mm    |
| Remplissage                  | `0,45`  | mm    |
| Remplissage solide interne   | `0,42`  | mm    |
| Supports                     | `0,42`  | mm    |

#### Jointure

| Paramètre                       | Valeur  | Unité |
|---------------------------------|:-------:|:-----:|
| Position de la jointure         |`Alignee`|       |
| Coutures eloignees              | ☐      |       |
| Jointure en echarpe             | ✅     |       |
| Seuil de l'angle de l'echarpe   | `155`   | °    |
| Echarpe sur tout le mur         | ☐      |       |
| Pas d'echarpe                   | `10`    |       |
| Joint en echarpe mur interieurs | ✅     |       |
| Remplacer reglage jointure      | ☐      |       |
| Vitesse d'essuyage automatique  | ✅     |       |

#### Precision

| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Rayon de fermeture du trou        |`0,049`  | mm    |
| Resolution                        |`0,012`  | mm    |
| Raccord en arc                    | ☐      |
| Compensation de trou X-Y          |  `0`    | mm    |
| Compensation de contour X-Y       |  `0`    | mm    |
| Compensation contour cercle/trou  |  ☐     |
| Compensation effet patte elephant |  `0,15` | mm    |
| Hauteur Z precise                 |  ☐     |

#### Lissage
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Type de lissage                   |`Pas de repassage`|    |

#### Generateur de mur
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Generateur de mur                 |`Classique`|    |

#### Avance
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Ordre des murs                         |`int/ ext`    |    |
| Remplissage en premier                 | ☐           |    |
| Debit des ponts                        |`1`           |    |
| Pont epais                             | ☐           |    |
| Pont au dessus trous lames             |`Aucun`       |    |
| Un seul mur surfaces supreieurs        |`Surface Sup.`|    |
| Une seule paroi sur la premiere couche | ☐            |    |
| Zone de discontinuite de la vitesse    | ✅           |    |
| Coeffcient de lissage                  |`4`           |    |
| Evitez de traverser les perimetres     | ☐            |    |
| Lissage de la vitesse de la paroi z    | ✅           |    |

## Resistance :
#### Parois
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Nombre de parois                 |`2`|    |
| Paroi supplementaire alternee                 | ☐ |    |
| Incrustation de la paroi dans remplissage                 | ☐ |    |
| Detecter les parois fines                 | ☐ |    |

#### Surfaces sup./inf.
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Motif couche superieure                 |`Ligne monotone`|    |
| Densite de la surface superieure                 |`100`|  %  |
| Couches superieures                 |`9`|    |
| Epaisseur coque sup                 |`1`|  mm  |
| Couches Penetration peinture superieur                |`9`|    |
| Motif couche inferieure                 |`Monotone`|    |
| Densite de la surface inferieure                 |`100`|  %  |
| Couches inferieures                |`7`|    |
| Epaisseur coque inf                 |`0`|  mm  |
| Couches Penetration peinture inferieure                |`7`|    |
| Motif de remplissage solide               |`Rectiligne`|    |

#### Remplissage
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Densite de remplissage                 |`15`|  %  |
| Remplissage multi-lignes                |`1`|    |
| Motif de remplissage                 |`Gyroide`|    |
| Longueur de l'ancre de remplissage                 |`400`|  %  |
| Longueur maximale de l'ancre de remplissage                 |`20`|  mm  |

#### Avance
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Chevauchement de remplissage/mur                |`15`|  %  |
| Angle de remplissage                |`45`|°  |
| Direction du pont                |`0`|°  |
| Seuil minimum de remplissage                |`15`|mm  |
| Combinaison de remplissage               | ☐ |  |
| Detecter un remplissage solide interne               | ✅ |  |
| Motif de sous-surface superieure              | `Monotone` |  |
| Assureur l'epaisseur verticale de la coque              | `Active` |  |
| Detecter les murs verticaux flottants               | ✅ |  |
| Filament de remplissage interne              | `Defaut` |  |
| Filament de remplissage solide              | `Defaut` |  |
| Filament des parois              | `Defaut` |  |

## Vitesse :
#### Vitesse premiere couche
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| 1iere couche                |`40`|  mm/s  |
| Remplissage premiere couche                |`70`|  mm/s  |

#### Autres couches
| Paramètre                         | Valeur  | Unité | Seuil |
|-----------------------------------|:-------:|:-----:|:-----:|
| Mur exterieur                |`60`|  mm/s  |
| Mur interieur                |`120`|  mm/s  |
| Perimetres courts                |`50`|  %  |
| Seuil perimetre court                |`0`|  mm  |
| Remplissage                |`100`|  mm/s  |
| Remplissage solide interne               |`120`|  mm/s  |
| Vitesse verticale de la coquille                |`80`|  %  |
| Surface superieur               |`120`|  mm/s  |
| Ralentir pour le surplomb               | ✅ |  |
|                |`60`|  mm/s  | `10%` |
|                |`30`|  mm/s  | `25%` |
| Vitesse de surplomb               |`10`|  mm/s  | `50%` |
|                |`10`|  mm/s  | `75%` |
|                |`10`|  mm/s  | `100%` |
| Ralentir en fonction de la hauteur               | ☐ |  |
| Pont              |`50`|  mm/s  |
| Remplissage d'espace              |`50`|  mm/s  |
| Support              |`150`|  mm/s  |
| Interface de support              |`80`|  mm/s  |

#### Vitesse de deplacement
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Deplacement               |`500`|  mm/s  |

#### Acceleration
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Impression normale              |`4000`|  mm/s  |
| Deplacement             |`10000`|  mm/s  |
| Deplacement de la couche initiale              |`6000`|  mm/s  |
| 1iere couche              |`500`|  mm/s  |
| Mur exterieur              |`2000`|  mm/s  |
| Mur interier              |`0`|  mm/s  |
| Surface superieure             |`2000`|  mm/s  |
| Remplissage              |`100`|  %  |

## Supports :
#### Supports
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Activer les supports             |✅|    |
| Type              |`Arborescent (auto)`|    |
| Style              |`Defaut`|    |
| Angle de seuil              |`75`|  °  |
| Sur plateau uniquement               | ✅ |  |
| Ne supporter que les regions critiques               | ☐ |  |
| Eliminer les petits surplombs              | ✅ |  |

#### Radeau
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Couches du radeau             |`0`| couches   |

#### Filament de support
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| support/base du radeau             |`PETG`|    |
| support/base d'interface            |`PLA`|    |

#### Avance
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Densite de premiere couche             |`90`| %   |
| Expansion de la premiere couche             |`-1`| mm   |
| Parois des supports             |`-1`|    |
| Distance Z superieure             |`0`| mm   |
| Motif de base            |`Grille rectiligne`|    |
| Espacement du motif de base             |`2,5`| mm   |
| Angle du motif            |`0`| °   |
| Couches d'interface superieures             |`3`| couches   |
| Motif d'interface             |`Rectiligne Entrelace`|    |
| Espacement de l'interface superieure             |`0`| mm   |
| Expansion du support             |`0`| mm   |
| Distance support/objet xy             |`0,35`| mm   |
| Z a la priorite sur X/Y             | ☐ |    |
| Support/obje ecart de premiere couche            |`0,2`| mm   |
| Longueur max des ponts           |`0`| mm   |
| Hauteur de la couche de support independante             | ☐ |    |

#### Soutien aux arbres
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Distance entre les branches             |`5`| mm   |
| Diametre de la branches             |`2`| mm   |
| Angle de la branche            |`45`| °   |
| Angle du diametre de la branche            |`5`| °   |
| Diametre de la pointe             |`0,8`| mm   |

## Autre :
#### Adherence au lit
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Boucle de jupe            |`2`|    |
| Hauteur de la jupe            |`1`|  couches  |
| Type de bordure            |`Bordure ext/int`|    |
| Largeur de la bordure            |`5`| mm   |
| Ecart bord-objet            |`0,1`| mm   |

#### Tour de Nettoyage
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Activer           | ✅ |    |
| Sauter des points           | ✅ |    |
| Nervures internes           | ☐ |    |
| Largeur           |`60`| mm   |
| Vitesse max           |`90`| mm/s   |
| Largeur de la bordure           |`Auto`|    |
| Remplissage trou           |`150`| %   |
| Paroi nervuree          | ✅ |    |
| Longueur de cote supplementaire           |`0`| mm   |
| Largeur de nervure           |`8`| mm   |
| Murs arrondis | ✅ |    |
| Repassage a plat           | ✅ |    |
| Repassage en ligne           | ✅ |    |
| Vitesse de repassage           |`10`|   |
| Raclage lateral apres changement d'outil          | ☐ |   |

#### Options de purge
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Rincer dans le remplissage d'objet          | ☐ |    |
| Rincer dans les supports de l'objet           | ✅ |    |

#### Mode special
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Mode de tranchage          |`Standard` |    |
| Sequence d'impression         |`Par couche` |    |
| Vase spirale          | ☐ |    |
| Timelapse         |`Instantane` |    |
| Surface Irreguliere         |`Aucun(peinture autorise)` |    |
| Mode de generation surface irreguliere        |`Deplacement` |    |
| Type de bruit surface irreguliere         |`Classique` |    |
| Distance de point de la surface irreguliere          |`0,8`| mm   |
| Epaisseur de la surface irreguliere          |`0,8`| mm   |
| Appliquer surface irreguliere 1iere couche          | ☐ |    |

#### Avance
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Activer la detection d'encrassement         | ☐ |    |
| Utiliser l'emboitement des poutres         | ☐ |    |
| Profondeur d'emboitement region segmentee         |`0`| mm   |

#### Sortie G-code
| Paramètre                         | Valeur  | Unité |
|-----------------------------------|:-------:|:-----:|
| Reduire retraction remplissage        |`Auto`|    |
