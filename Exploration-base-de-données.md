# Requêtes d'exploration

* Sélection de la table person, cette requête permet d'afficher la table person en jointure avec la table pursuit, cela permet ainsi de savoir quelle personne poursuit quelle activité : 

```
SELECT p.pk_person,
       p.name,
       p.sex,
       p.death_date,
       p.definition AS person_definition,
       p.label AS person_label,
       p.notes AS person_notes,
       p.import_metadata AS person_import_metadata,
       p.original_uri,
       p.fk_appellation,
       purs.pk_pursuit,
       purs.label AS pursuit_label,
       purs.begin_date,
       purs.end_date,
       purs.definition AS pursuit_definition,
       purs.notes AS pursuit_notes,
       purs.import_metadata AS pursuit_import_metadata,
       purs.fk_occupation,
       purs.fk_geo_place
FROM person p
INNER JOIN pursuit purs ON p.pk_person = purs.fk_person
```

* Mêmes fonctions avec la requête view

```
CREATE VIEW v_person_pursuit AS
SELECT 
    p.pk_person,
    p.name,
    p.sex,
    p.death_date,
    p.definition AS person_definition,
    p.label AS person_label,
    p.notes AS person_notes,
    p.import_metadata AS person_import_metadata,
    p.original_uri,
    p.fk_appellation,
    purs.pk_pursuit,
    purs.label AS pursuit_label,
    purs.begin_date,
    purs.end_date,
    purs.definition AS pursuit_definition,
    purs.notes AS pursuit_notes,
    purs.import_metadata AS pursuit_import_metadata,
    purs.fk_occupation,
    purs.fk_geo_place
FROM person p
INNER JOIN pursuit purs ON p.pk_person = purs.fk_person;
```



* Cette deuxième requête permet d'associer les noms des organisations à leurs emplacements géographiques respectifs.

```
SELECT o.pk_organisation,
       o.name AS organisation_name,
       gp.name AS place_name,
       gp.longitude,
       gp.latitude
  FROM organisation o
  JOIN geographical_place gp ON o.fk_geographical_place = gp.pk_geographical_place

```

Même requête avec la fonction view : 

```
CREATE VIEW v_person_pursuit AS
SELECT o.pk_organisation,
       o.name AS organisation_name,
       gp.name AS place_name,
       gp.longitude,
       gp.latitude
  FROM organisation o
  JOIN geographical_place gp ON o.fk_geographical_place = gp.pk_geographical_place

```


