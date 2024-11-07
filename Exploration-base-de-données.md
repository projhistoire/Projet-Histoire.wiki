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

Cette deuxième requête permet de joindre les noms des organisations avec leur emplacement géographique respectifs : 

```
SELECT o.pk_organisation,
       o.name AS organisation_name,
       gp.name AS place_name,
       gp.longitude,
       gp.latitude
  FROM organisation o
  JOIN geographical_place gp ON o.fk_geographical_place = gp.pk_geographical_place

```


