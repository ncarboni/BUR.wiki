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

## Interesting properties Persons

people.person.nationality  
people.deceased_person  
people.family  
people.family_member  
people.measured_person  
people.person  
people.place_of_interment  
people.deceased_person.date_of_burial  
people.deceased_person.date_of_death  
people.person.date_of_birth  
people.person.place_of_birth  
common.topic.description  
type.object.name  


## Queries

#### Date Birth

```sparql
"http://localhost:3030/freebase?query=" + escape("SELECT ?date WHERE {<" + value + "> <http://rdf.freebase.com/ns/people.person.date_of_birth> ?date .} LIMIT 1", 'url')
```

#### Date Death

```sparql
"http://localhost:3030/freebase?query=" + escape("SELECT ?date WHERE {<" + value + "> <http://rdf.freebase.com/ns/people.deceased_person.date_of_death> ?date .} LIMIT 1", 'url')
```

#### Place Death


```
"http://localhost:3030/freebase?query=" + escape("SELECT ?placeName WHERE {<" + value + "> <http://rdf.freebase.com/ns/people.deceased_person.place_of_death> ?place . ?place <http://rdf.freebase.com/ns/type.object.name> ?placeName . FILTER (lang(?placeName) = 'en')} LIMIT 1", 'url')
```

#### Object name en

```sparql
"http://localhost:3030/freebase?query=" + escape("SELECT ?itemLabel WHERE {<" + value + "> <http://rdf.freebase.com/ns/type.object.name> ?itemLabel . FILTER (lang(?itemLabel) = 'en')} LIMIT 1", 'url')
```

#### Object name de

```sparql
"http://localhost:3030/freebase?query=" + escape("SELECT ?itemLabel WHERE {<" + value + "> <http://rdf.freebase.com/ns/type.object.name> ?itemLabel . FILTER (lang(?itemLabel) = 'de')} LIMIT 1", 'url')
```

#### Object name it

```sparql
"http://localhost:3030/freebase?query=" + escape("SELECT ?itemLabel WHERE {<" + value + "> <http://rdf.freebase.com/ns/type.object.name> ?itemLabel . FILTER (lang(?itemLabel) = 'it')} LIMIT 1", 'url')
```

#### Object description

```sparql
"http://localhost:3030/freebase?query=" + escape("SELECT ?description WHERE {<" + value + "> <http://rdf.freebase.com/ns/common.topic.description> ?description . } LIMIT 1", 'url')
```

#### Place of birth

```
"http://localhost:3030/freebase?query=" + escape("SELECT ?placeName WHERE {<" + value + "> <http://rdf.freebase.com/ns/people.person.place_of_birth> ?place . ?place <http://rdf.freebase.com/ns/type.object.name> ?placeName . FILTER (lang(?placeName) = 'en') }", 'url')
```


#### Nationality

```
"http://localhost:3030/freebase?query=" + escape("SELECT ?placeName WHERE {<" + value + "> <http://rdf.freebase.com/ns/people.person.nationality> ?place . ?place <http://rdf.freebase.com/ns/type.object.name> ?placeName . FILTER (lang(?placeName) = 'en') }", 'url')
```

#### Equivalent URI

```
"http://localhost:3030/freebase?query=" + escape("SELECT ?o WHERE {<" + value + "> <http://rdf.freebase.com/ns/common.topic.topic_equivalent_webpage> ?o . } ", 'url')
```

## Issues

Loaded only a subset of Freebase. Some queries have no results because the path requires to cross too many nodes