# Requêtes d'exploration

* Sélection de la table occupation avec la table appellation afin de déterminer qui a occupé quelle occupation : 

```
SELECT o.name AS occupation_name, a.name AS appellation_name
FROM occupation o
JOIN appellation a ON o.pk_occupation = a.pk_appellation
ORDER BY o.name ASC
```

Mêmes fonctions avec la requête view

```
CREATE VIEW occupation_appellation_view AS
SELECT o.name AS occupation_name, a.name AS appellation_name
FROM occupation o
JOIN appellation a ON o.pk_occupation = a.pk_appellation
ORDER BY o.name ASC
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

* Requête qui lie la table person à la table appellation afin de savoir quelle personne a quelle appellation : 

```
SELECT 
    p.pk_person,
    p.name AS person_name,
    p.sex,
    p.death_date,
    a.name AS appellation_name
FROM person p
LEFT JOIN appellation a ON p.fk_appellation = a.pk_appellation;

```



