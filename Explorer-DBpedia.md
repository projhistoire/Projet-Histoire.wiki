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







