
Cette page met en avant les résultats importants provenant des carnets python suivant : 

* [Distribution continents 1](https://github.com/projhistoire/Projet-Histoire/blob/main/notebooks_jupyter/wdt_distribution_continents_triplestore.ipynb)
* [Distribution continents 2 ](https://github.com/projhistoire/Projet-Histoire/blob/main/notebooks_jupyter/wdt_bivariee_generations_continents_triplestore.ipynb)
* [Distribution continents 3](https://github.com/projhistoire/Projet-Histoire/blob/main/notebooks_jupyter/wdt_AFC_generations_continents_triplestore.ipynb)

# Répartition des générations en fonction des continents

Sur le graphique ci-dessous, la population des astronautes est répartie par génération de 25 ans. La structure des générations selon le continent de provenance y est également représentée.

L’axe des abscisses indique les différentes générations, tandis que l’axe des ordonnées représente les effectifs par génération, en fonction du continent d’origine.

On peut constater une surreprésentation marquée des astronautes originaires du nord des États-Unis. Par la suite, l’Eurasie occupe également une place importante dans la répartition géographique des astronautes. Les continents comptant le moins d’astronautes sont l’Afrique, l’Amérique du Sud et l’Océanie.

Un autre élément notable est l’augmentation significative du nombre d’astronautes provenant d’Amérique du Nord et d’Eurasie au cours des générations 1925-1949 et 1950-1974.


![Générations et continents](https://github.com/user-attachments/assets/0a79b712-c167-4b01-ae8c-43235fe1b536)

# Résidus Chi² 

Sur la figure suivante sont représentés les résultats du test du Chi². L’objectif de ce test est de mesurer l’écart entre les effectifs observés d’astronautes selon les continents et les effectifs attendus au sein de chaque génération.

Par exemple, lorsqu’il y a plus d’astronautes que prévu dans une cellule (surreprésentation), la valeur du résidu est positive et la case est colorée en rouge. À l’inverse, une sous-représentation (moins d’astronautes que prévu) se traduit par une valeur négative et une coloration bleue.

Concernant la première génération (1900-1924), les valeurs des résidus sont globalement faibles, ce qui indique peu de différences entre les données observées et attendues. On note toutefois une surreprésentation modérée des astronautes originaires d’Europe (résidu de 2.3) et d’Eurasie (2.0).

La génération suivante (1925-1949) présente peu de résultats très marqués, mais on observe une forte sous-représentation des astronautes asiatiques (-3.9) et une sous-représentation plus modérée des Européens (-1.5). En revanche, les astronautes originaires d’Eurasie sont légèrement surreprésentés (2.6).

Pour les astronautes nés entre 1950 et 1974, on remarque une sous-représentation en Eurasie (-2.2) et une légère surreprésentation en Amérique du Nord (1.7).

À l’inverse, la génération de 1975 à 1999 est marquée par une forte surreprésentation des astronautes asiatiques (6.8) et une sous-représentation notable des astronautes nord-américains (-3.4).

Enfin, la génération la plus récente (2000-2024) ne présente pas de résultats très discriminants, à l’exception d’une surreprésentation modérée des astronautes originaires d’Asie (3.1).


![Résidus_ch2_continent_générations](https://github.com/user-attachments/assets/f636565b-d568-48ce-b817-73b764596592)


# AFC générations et continents

![AFC_générations_continents](https://github.com/user-attachments/assets/b81eb572-cf4c-450e-beea-e31f2b1dc3cd)

Sur la figure ci-dessus sont représentés les résultats d’une analyse des correspondances. L’objectif est ici d’examiner les liens entre deux variables qualitatives : la génération des astronautes et leur continent de naissance.

L’axe des abscisses (X) correspond à la première dimension, qui explique 74,07 % de l’information, tandis que l’axe des ordonnées (Y) représente la deuxième dimension, expliquant 20,05 % de l’information. Ensemble, ces deux dimensions permettent d’expliquer 94,12 % de la variance totale, ce qui garantit une bonne représentation des données sur le plan factoriel.

D’un point de vue analytique, plus une génération et un continent sont proches dans l’espace représenté, plus leur association est forte.
On observe tout d’abord que la première génération d’astronautes (1900–1924) est proche du continent eurasien, suggérant que les premiers astronautes provenaient majoritairement de cette région.

La deuxième génération (1925–1949) présente également une forte association avec l’Eurasie et, dans une moindre mesure, avec l’Europe.
La troisième génération (1950–1974) est très proche de l’Amérique du Nord, indiquant qu’un grand nombre d’astronautes de cette période sont nés sur ce continent.

La quatrième génération (1975–1999) semble davantage associée à l’Océanie, bien que la proximité soit moins marquée que pour les générations précédentes.

Enfin, la dernière génération (2000–2024) apparaît très éloignée de l’ensemble des continents. Cela s’explique probablement par un effectif encore très faible.

Ainsi, on peut observer que la répartition géographique des astronautes a évolué au fil des générations, en passant d’une forte concentration en Eurasie à une prédominance nord-américaine, avant de s’élargir progressivement à d’autres continents. 

