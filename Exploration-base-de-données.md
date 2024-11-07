# Requêtes d'exploration

Sélection de la table pursuit, cette requête permet d'afficher la table pursuit avec les personnes ainsi que les occupations:

```
SELECT pk_pursuit,
       begin_date,
       end_date,
       definition,
       fk_person,
       fk_occupation,
  FROM pursuit;
```


