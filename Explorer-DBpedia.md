# Requêtes d'exploration

### Occupation : astronaute

```
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>

SELECT DISTINCT ?thing_1 ?birthDate
WHERE { ?thing_1 dbo:occupation dbr:Astronaut .
    OPTIONAL { 
               ?thing_1 dbo:birthYear ?birthDate .
               }
      }

```

* Cette requête liste 74 astronautes (22 novembre 2024)

```PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX dbp: <http://dbpedia.org/property/>
SELECT (COUNT(*) as ?effectif)
WHERE { ?thing_1 dbo:occupation dbr:Astronaut .
      }
```






