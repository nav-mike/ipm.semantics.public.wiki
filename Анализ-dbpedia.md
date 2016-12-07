### Поиск по запросу `data mining`

https://dbpedia.org/sparql?default-graph-uri=http%3A%2F%2Fdbpedia.org&query=select+distinct+*+where+%7B%0D%0A%3Fconcept+rdfs%3Alabel+%3Flabel+.%0D%0A%3Fconcept+rdf%3Atype+%3Ftype+.%0D%0AFILTER+regex%28str%28%3Flabel%29%2C+%22data+mining%22%2C+%22i%22+%29%0D%0A%7D+LIMIT+100&format=text%2Fhtml&CXML_redir_for_subjs=121&CXML_redir_for_hrefs=&timeout=30000&debug=on

### `type is Concept`

http://dbpedia.org/page/Category:Data_mining_and_machine_learning_software

### `type is Think`

http://dbpedia.org/page/Data_mining

### `type is Periodikum`

http://dbpedia.org/page/Data_Mining_and_Knowledge_Discovery



`
select distinct * where {
?concept rdfs:label ?label .
?concept rdf:type <http://www.w3.org/2002/07/owl#Thing> .
?concept rdfs:comment ?description .
FILTER regex(str(?label), "data mining", "i" ) .
FILTER ( lang(?label) = "ru" ) .
FILTER ( lang(?description) = "ru" )
} LIMIT 1
`