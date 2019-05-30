## Wiki Commons
Taking the URL of the images extracted from Wikidata using the API of Wikimedia Commons

```
"https://commons.wikimedia.org/w/api.php?action=query&format=json&prop=imageinfo&iiprop=url&titles=" + escape("File:" + value, 'url')
```


## Wikidata

Query to obtain object description in english. SPARQL over HTTP from OpenRefine:

```
"https://query.wikidata.org/sparql?query=SELECT%20%3Fvalue%20%0AWHERE%20%0A%7B%0A%20%20wd%3A" + value + "%20schema%3Adescription%20%3Fvalue.%0A%20%20FILTER%20(lang(%3Fvalue)%20%3D%20'de')%0A%20%20%0A%7D"
```

```turtle
@prefix geosparql: <http://www.opengis.net/ont/geosparql#> .
@prefix owl:   <http://www.w3.org/2002/07/owl#> .
@prefix rdf:   <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xml:   <http://www.w3.org/XML/1998/namespace> .
@prefix xsd:   <http://www.w3.org/2001/XMLSchema#> .
@prefix skos:  <http://www.w3.org/2004/02/skos/core#> .
@prefix crmpc: <http://www.cidoc-crm.org/cidoc-crm/> .
@prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bur_letter: <https://burckhardtsource.org/> .
@prefix bur:   <https://burckhardtsource.org/data/> .
@prefix crm:   <http://www.cidoc-crm.org/cidoc-crm/> .

<https://burckhardtsource.org/vocab/Correspondance/>
        a       crm:E55_Type .

<https://burckhardtsource.org/data/place/Q1726>
        a           crm:E53_Place ;
        rdfs:label  "München" .

<https://burckhardtsource.org/data/event/3175dfe9-dafa-429e-9f7e-f800e6e24f31>
        a                crm:E7_Activity ;
        crm:P2_has_type  <https://burckhardtsource.org/vocab/Correspondance/> , <https://burckhardtsource.org/vocab/Exchange/> .

<https://burckhardtsource.org/data/event/3175dfe9-dafa-429e-9f7e-f800e6e24f31/timespan>
        a                          crm:E52_Time-Span ;
        crm:P81a_end_of_the_begin  "1890-07-03T00:00:00"^^xsd:dateTime ;
        crm:P81b_begin_of_the_end  "1890-07-03T23:59:59"^^xsd:dateTime .

<https://burckhardtsource.org/vocab/Compilation/>
        a           crm:E55_Type ;
        rdfs:label  "compilation"@en .

<https://burckhardtsource.org/letter/811/identifier>
        a           crm:E42_Identifier ;
        rdfs:label  "811" .

<https://burckhardtsource.org/data/event/exchange/811>
        a                      crm:E7_Activity ;
        rdf:value              "Sends B. a copy of his essay «Die Sixtinische Decke Michelangelo's»: it was not really suitable for his monographical study «Die Jugendwerke des Michelangelo» and therefore it has been published in «Repertorium für Kunstwissenschaft». Comments on his recently nominated colleague Berthold Riehl."@en ;
        rdfs:label             "Sends B. a copy of his essay «Die Sixtinische Decke Michelangelo's»: it was not really suitable for his monographical study «Die Jugendwerke des Michelangelo» and therefore it has been published in «Repertorium für Kunstwissenschaft». Comments on his recently nominated colleague Berthold Riehl." ;
        crm:P2_has_type        <https://burckhardtsource.org/vocab/Exchange/> ;
        crm:P9i_forms_part_of  <https://burckhardtsource.org/data/event/3175dfe9-dafa-429e-9f7e-f800e6e24f31> .

<https://burckhardtsource.org/vocab/Exchange/>
        a       crm:E55_Type .

<https://burckhardtsource.org/data/person/Q123466/>
        a           crm:E21_Person ;
        rdfs:label  "Wölfflin, Heinrich" .

<https://burckhardtsource.org/letter/811>
        a                        crm:E22_Man-Made_Object ;
        crm:P1_is_identified_by  <https://burckhardtsource.org/letter/811/identifier> .

<https://burckhardtsource.org/data/event/9bf68b17-b59b-4b81-a47e-075f2cec18d0>
        a                           crm:E12_Production ;
        crm:P108_has_produced       <https://burckhardtsource.org/letter/811> ;
        crm:P134i_was_continued_by  <https://burckhardtsource.org/data/event/3175dfe9-dafa-429e-9f7e-f800e6e24f31> ;
        crm:P14_carried_out_by      <https://burckhardtsource.org/data/person/Q123466/> ;
        crm:P2_has_type             <https://burckhardtsource.org/vocab/Compilation/> ;
        crm:P4_has_time-span        <https://burckhardtsource.org/data/event/3175dfe9-dafa-429e-9f7e-f800e6e24f31/timespan> ;
        crm:P7_took_place_at        <https://burckhardtsource.org/data/place/Q1726> ;
        crm:P9i_forms_part_of       <https://burckhardtsource.org/data/event/exchange/811> , <https://burckhardtsource.org/data/event/3175dfe9-dafa-429e-9f7e-f800e6e24f31> .

```