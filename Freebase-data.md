Getting information out from freebase:

Load to fuseki
Check schemas
Convert freebase to old format `http://rdf.freebase.com/ns/m.03ktch` (new column)
Defines SPARQLs

Use SPARQL over HTTP

Example

```sparql
http://localhost:3030/freebase?query=SELECT ?subject ?predicate ?object WHERE {<http://rdf.freebase.com/ns/m.035wpv> ?predicate ?object}LIMIT 25
```
