# Requêtes d'exploration

Sélection de la table pursuit, cette requête permet d'afficher la table pursuit en jointure avec la table person (colonne des identifiants des personnes) : 

```
SELECT 
    pursuit.pk_pursuit,
    pursuit.label,
    pursuit.begin_date,
    pursuit.end_date,
    pursuit.definition,
    pursuit.notes,
    pursuit.import_metadata,
    pursuit.fk_person,
    pursuit.fk_occupation,
    pursuit.fk_geo_place
FROM 
    pursuit
    
INNER JOIN 
    person 
ON 
    pursuit.fk_person = person.pk_person;
```


