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

