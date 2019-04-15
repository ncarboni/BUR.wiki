# URI construction

### Base uri

https://burckhardtsource.org/data/



### For the entity reconciled or added to Wikidata

* Person
* Place
* Book

Enrich the DB with identifiers from wikidata and use them to construct uri in the form of:  

`bur/{entity_type}/{wikidata_id}`

### For the entities not added in Wikidata.

1. Add UUID for each of them in the database
2. Export it in the XML and map it as value of the identifier following the schema

`bur/{entity_type}/{UUID}`



