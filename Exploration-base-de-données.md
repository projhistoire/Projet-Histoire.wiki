# Requêtes d'exploration

`CREATE VIEW pursuit_view AS
SELECT 
    pk_pursuit,
    label,
    begin_date,
    end_date,
    fk_person,
    fk_occupation,
    fk_geo_place
FROM pursuit;`