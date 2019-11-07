Voor mijn code heb ik de volgende data nodig:
- Objecten met type foto
- Titels van deze objecten
- Afbeeldingen van deze objecten
- Latitude en longitude van deze objecten

Na de les van Ivo heb ik mijn uiteindelijk querie geschreven
```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?cho ?title ?typeLabel ?img ?placeName ?lat ?long WHERE {

  <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .
  
  ?cho dc:title ?title .
  ?cho edm:isShownBy ?img .
  ?cho dct:spatial ?place .
  ?place skos:prefLabel ?placeName . 
  ?place skos:exactMatch/wgs84:lat ?lat .
  ?place skos:exactMatch/wgs84:long ?long .
  
}
```

Deze code haalt nu alle objecten op met het type 'foto' en daarbij komt dan een titel, een afbeelding, een plaatsnaam en de latitude en longitude. 