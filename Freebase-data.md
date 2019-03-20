Getting information out from freebase:

Load to fuseki
Check schemas
Defines SPARQLs

Use SPARQL over HTTP

Example

```http://localhost:3030/freebase?query=SELECT ?subject ?predicate ?object WHERE {<http://rdf.freebase.com/ns/m.035wpv> ?predicate ?object}LIMIT 25```