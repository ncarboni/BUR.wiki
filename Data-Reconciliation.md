# List of data cleaning and reconciliation steps

<!-- MarkdownTOC -->

- [Reconciled with wikidata ids using freebase ids](#reconciled-with-wikidata-ids-using-freebase-ids)
- [Added Images based on wikidata id](#added-images-based-on-wikidata-id)

<!-- /MarkdownTOC -->




## Reconciled with wikidata ids using freebase ids

**Database**: item  
**Table**: item  
**Software used**: Openrefine  
#### Changes:  


Translation of SPARQL query:


```SPARQL
SELECT ?entity {
  ?entity wdt:P646 "/m/015wn4" .
}
```

in Openrefine:

```
"https://query.wikidata.org/sparql?query=SELECT%20%3Fentity%20%7B%0A%20%20%3Fentity%20wdt%3AP646%20"+ '"' + value + '".%0A%7D'
```

where value is the freebase identifier

## Added Images based on wikidata id

**Database**: item    
**Table**: item  
**Software used**: Openrefine   
#### Changes:    


Translation of SPARQL query:

```SPARQL
SELECT ?item
WHERE
{
wd:Q88748 wdt:P18 ?item
}
LIMIT 100
```
in Openrefine:

```
"https://query.wikidata.org/sparql?query=%23Items%20with%20specific%20picture%0A%23added%20before%202016-10%0A%0ASELECT%20%3Fitem%0AWHERE%0A%7B%0Awd%3A" + value + "%20wdt%3AP18%20%3Fitem%0A%7D%0ALIMIT%201"
```

where value is the wikidata class id


## Reconciled with wikidata ids using Bildindex der Kunst und Architektur ID

**Database**: item  
**Table**: item  
**Software used**: Openrefine  
#### Changes:  


Translation of SPARQL query:


```SPARQL
SELECT ?entity {
  ?entity wdt:P2092 "20369391" .
}
```

in Openrefine:

```
"https://query.wikidata.org/sparql?query=SELECT%20%3Fentity%20%7B%0A%20%20%3Fentity%20wdt%3AP2092%20"+ '"' + value + '".%0A%7D'
```

where value is the Kunst und Architektur identifier