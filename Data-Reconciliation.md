# BUR

## Connection between item table + letter + annotations

ID of the resource in db "k" table "item" is the same as in db "BUR", table "letter".

For retrieving information using SPARQL

```
SELECT ?entity {
  ?entity wdt:P646 "/m/015wn4" .
}
```



where /m/015wn4 is the freebase identifier

URL for the query to be used in Openrefine:

```
"https://query.wikidata.org/sparql?query=SELECT%20%3Fentity%20%7B%0A%20%20%3Fentity%20wdt%3AP646%20"+ '"' + value + '".%0A%7D'
```

where value is the freebase identifier


**issues**
+ How to reconcile freebase item with wikidata?  
+ What to keep?  
+ wikidata to image  


### Query for images


```SPARQL
SELECT ?item
WHERE
{
wd:Q88748 wdt:P18 ?item
}
LIMIT 100
```

on Openrefine:

```
"https://query.wikidata.org/sparql?query=%23Items%20with%20specific%20picture%0A%23added%20before%202016-10%0A%0ASELECT%20%3Fitem%0AWHERE%0A%7B%0Awd%3A" + value + "%20wdt%3AP18%20%3Fitem%0A%7D%0ALIMIT%201"
```