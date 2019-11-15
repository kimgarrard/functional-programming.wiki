Dit is een logboek waarin ik per dag heb opgeschreven wat ik heb gedaan en geleerd.

## Ma 04-11
Vandaag zijn we een nieuw vak begonnen, genaamd ‘functional programming’. In de ochtend kwam Rik (een opdrachtgever) langs om te vertellen over wat hij graag zou willen zien. Dit waren ideeën voor datavisualisaties met de NMVW data. 
Het doel van vandaag was om een concept neer te zetten, een repo aan te maken en je wiki bij te werken. 

Ik ben begonnen met naar de collectie te kijken om inspiratie op te doen, hierna ben ik een beetje gaan brainstormen. Ik heb meerdere ideeën opgeschreven, maar daar was ik nog niet enthousiast hierover. Toen ben ik als 'pauze' het [artikel](https://www.freecodecamp.org/news/the-junior-developers-guide-to-writing-super-clean-and-readable-code-cd2568e08aae/) over schone en leesbare code gaan lezen. 
Hierna ben ik verder gegaan met nadenken over mijn concept, ik had eerst bedacht dat ik iets met tijd wilde doen. Dat je bijvoorbeeld kon zien welke foto's er over de tijd verzameld zijn. Daarna kreeg ik een ander leuk idee: dat je een wereldkaart ziet gemaakt van foto’s, waarbij je per continent de foto’s ziet die daar zijn gemaakt. Hiervan weet ik alleen niet of dit überhaupt mogelijk is. 

Dit idee heb ik geschetst:

![Schets](https://user-images.githubusercontent.com/43337685/68198081-a98bf600-ffbb-11e9-9abf-7ab35315571e.png)

Verder heb ik alvast twee SPARQL queries geschreven, de ene met foto's en het (exacte) jaartal erbij:

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cho ?title ?img ?typeLabel ?date WHERE {

  <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .

  ?cho edm:object ?type .
  ?cho dc:title ?title .
  ?cho edm:isShownBy ?img .
  ?cho dct:created ?date .
  BIND (xsd:gYear(?date) AS ?year) .
  
  FILTER langMatches(lang(?title), "ned")

} 
```

Bovenstaande code haalt alle foto's op (met type foto) met een titel, afbeelding en jaartal. 

De andere querie haalt foto's op binnen een continent met een URI:

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?cho ?title ?img ?typeLabel ?placeName WHERE {

  <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
  <https://hdl.handle.net/20.500.11840/termmaster3> skos:narrower* ?place .
  
  ?type skos:prefLabel ?typeLabel .
  ?place skos:prefLabel ?placeName .

  ?cho edm:object ?type .
  ?cho dc:title ?title .
  ?cho edm:isShownBy ?img .
  ?cho dct:spatial ?place .
  
  FILTER langMatches(lang(?title), "ned")

} 
```

Deze haalt alle foto's op die binnen het continent Afrika vallen. De querie lijkt alleen niet helemaal te kloppen, want dit geeft maar 34 resultaten. Hiervoor ga ik morgen Ivo even een bericht sturen op slack. 

## Di 05-11
In de ochtend begonnen we met een college van Danny over data opschonen en een beetje over D3. Tijdens de presentatie ging ik een beetje twijfelen over mijn concept, of dit eigenlijk wel kon met D3. Hierna heb ik met Laurens overlegd en heb ik mijn concept een klein beetje aangepast, nu worden de foto's op de kaart geplot als 'points' (die weergegeven worden met de foto's). Mijn vorige idee was dat simpelweg alle foto's uit het continent worden laten zien, maar dan in de vorm van het continent. Ook hebben we in stappen opgeschreven wat er moet gebeuren:

- [ ] Data ophalen : foto's (type) & plaats (latitude, longitude) 
- [ ] Querie in javascript zetten (omzetten in json)
- [ ] Plotten in webtool, exploreren
- [ ] Data transformeren, data laden in D3


Omdat de latitude en longitude waarschijnlijk pas woensdag beschikbaar is, kan ik vandaag nog niks met SPARQL doen of exploreren met de data. 

Hierom ben ik verder gegaan met oefenen met het opschonen van data, ik ben begonnen met de basis van split en replace en heb dit in codepen gedaan. 

```javascript
let mijnNaam = "Kim Garrard"
    .split(" ")

console.log(mijnNaam)

let mijnNaamTwee = "Kim Garrard"
    .split(" ")[0]
    .replace("Kim", "Kimmie")

console.log(mijnNaamTwee)
```

Hier maak ik eerst aparte arrays aan met split. Vervolgens heb ik mijn voornaam veranderd aan de hand van replace. 
Hierna wilde ik meer oefenen door aan de slag te gaan met de data van de enquete, ik wilde bij de geboortedata alle mensen die ingevuld hadden dat ze in 2019 geboren zijn veranderen in 'geen antwoord'.

```javascript
let geboortedata = `GEBOORTEDATA KOLOM`
    .split("\n")
    // .replace("00", "HA")

console.log(geboortedata)
```

Ik ben begonnen met de kolom copy pasten en te splitten op enters, zodat alle geboortedata in een losse array staan. Vervolgens wilde ik getallen replacen, maar dat lukte niet op deze manier. Daarom heb ik een forEach loop gebruikt. 

```javascript
geboortedata.forEach(function(element, c) {
  if(element === '29-10-94') geboortedata[c] = 'OK'
  console.log(element);
});

console.log(geboortedata)
```

Verder zag ik dat er een datum anders was geschreven, deze heb ik omgeschreven. Hoe ik dat hier heb gedaan is een beetje omslachtig, aangezien het ook met de .replace had gekund. 
```javascript
geboortedata.forEach(function(element, c) {
  if(element === '1/1/0001') geboortedata[c] = '01-01-01'
  console.log(element);
});

console.log(geboortedata)
```

Daarna ben ik verder gegaan met alle geboortedata, ik wilde de laatste twee getallen veranderen. Het lukte me alleen niet om die te pakken, ik dacht dat dit met .indexOf of .slice zou kunnen. Ik heb de documentatie wel gelezen op MDN maar ik kwam er nog niet helemaal uit. 

```javascript
geboortedata.forEach(function(element, c) {
geboortedata[0] = geboortedata[0].slice(0, geboortedata[0].indexOf(“00)) + “TEST”
});

console.log(geboortedata)
```

Dit is wat ik vandaag geprobeerd heb, maar helaas is het dus nog niet gelukt. Morgen wil ik weer verder gaan met de data opschoenen. 

## Wo 06-11
Vandaag ben ik begonnen met een snelle schets van mijn idee digitaal te maken, dit is hoe ik het eigenlijk zou willen (ik heb geen idee of dat zal lukken). 

![WorldMap_CollageTitle2](https://user-images.githubusercontent.com/43337685/68288942-95acc680-0085-11ea-867f-2aeae3dbbf95.png)

Daarna kregen we les van Ivo, hij heeft uitgelegd wat er nu allemaal mogelijk was. Na de uitleg ben ik bezig geweest met mijn querie schrijven. Dit lukte eerst niet helemaal, mijn code zag er eerst zo uit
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

SELECT ?cho ?title ?typeLabel ?img ?lat ?long WHERE {

  <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .
  
  ?cho dc:title ?title .
  ?cho edm:isShownBy ?img .
  ?cho skos:exactMatch/wgs84:lat ?lat .
  ?cho skos:exactMatch/wgs84:long ?long .
  
}
```

Hier ben ik even mee gaan spelen, maar ik kwam er niet uit. Toen kwam Ivo met extra uitleg, en zei hij dat het wel belangrijk was om de dct:spatial te gebruiken. Als je deze niet gebruikt werkt het namelijk niet. 

Dit is nu mijn code 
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

Nu ik de querie heb geschreven wilde ik weer verder gaan met de data opschonen. In de slack heb ik eerst [dit document](https://docs.google.com/presentation/d/1ynCL4B4DyQ65V3cvjfZvbT2a9YrITbhUUUICoOjAP4c/edit#slide=id.g7081ab7627_0_38) goed bekeken, deze vond ik echt heel handig! Omdat ik dit document had gelezen en alles nu beter snapte, is het me al snel gelukt om de array te veranderen als de geboortedatum eindigt met 19. 

```javascript
geboortedata.forEach(function(element, c) {
  if(element.endsWith('19')) geboortedata[c] = ''
  console.log(element);
});

console.log(geboortedata)
```

Wat ik alleen wil is iets schrijven met een if, wanneer de laatste twee getallen hoger zijn dan .., replace de array dan met ''. Ook zijn er nog veel meer dingen die ik aan wil passen, zo had iemand een geboortdatum anders opgeschreven (1/1/0001). Ik wil er ook voor zorgen dat dit aangepast wordt, hier ga ik morgen mee verder. 

## Do 07-11
Stap voor stap de dingen die ik in de geboortedata wil opschonen:
- [ ] forEach vervangen door .map
- [ ] Vervang alle '/' met '-'.
- [ ] Wanneer laatste twee cijfers hoger zijn dan 05, maak dan de array '' (leeg). 
- [ ] Wanneer de cijfers voor de '-' (xx-xx-1999), de x in dit geval, uit 1 cijfer bestaat, zet er dan een 0 voor.
- [ ] Wanneer de laatste cijfers (01/01/xxxx) uit meer dan twee cijfers bestaan, verwijder dan de voorste cijfers totdat de laatste twee over blijven. 
- [ ] Vervang alle lege arrays met 'null'
- [ ] Omschrijven in functies en functional programming

Ik ben begonnen met het vervangen van de '/' met de '-'. Op internet heb ik gezocht hoe je de '/' kunt vervangen. Eerst had ik het met '/' gedaan, maar toen werd alleen de eerste vervangen. Door de /g te gebruiken werd het wel overal toegepast. 

```javascript
geboortedata.forEach(function(element, c) {
  geboortedata[c] = element.replace(/\//g, '-')
  if(element.endsWith('19')) geboortedata[c] = ''
});
```

Hierna heb ik de forEarch functie vervangen met .map. Dit lukte eerst nog niet, maar uiteindelijk kwam ik erachter dat je dan een nieuwe variabele aan moet maken en return moet gebruiken. 
```javascript
let newArray = geboortedata.map(el => {
  return el.replace(/\//g, '-')
  console.log(el)
});

console.log(newArray)
```

Daarna heb ik alle data die eindigde met '19' (dus 2019), vervangen door deze waarde leeg te laten. 
```javascript
let newArray = geboortedata.map(el => {
  return el.replace(/\//g, '-')
  if(el.endsWith('19')) el = ''
  
  return el;
});

console.log(newArray)
```

Dit heb ik eerst met bovenstaande manier geprobeerd, maar dit werkte helaas niet. Dat komt omdat wanneer je de return maar 1 keer kan gebruiken, daarna gebeurt er niks meer. Na veel priegelen is het me uiteindelijk gelukt

```javascript
let newArray = geboortedata.map(el => {
  el = el.replace(/\//g, '-') 
  if(el.endsWith('19')) el = ''
  
  return el;
});

console.log(newArray)

```

Hierna ben ik mijn code in Atom gaan schrijven (in plaats van in codepen) en heb ik de code in functies opgeschreven. Nadat dit gelukt was, wilde ik ook nog de '1-1-0001' datum fixen. Dit wilde ik doen door er '01-01-01' van te maken. Dit wilde ik niet alleen voor deze specifiek schrijven, maar voor in het algemeen. Ik wilde ervoor zorgen dat de structuur van de datum altijd xx-xx-xx zou worden. 

Dit vond ik echt heel lastig, ik kwam er echt niet uit. Ik heb het geprobeerd met .indexOf en met .charAt, maar dit lukte niet. Uiteindelijk ben ik er met hulp van Laurens uit gekomen. Hij heeft mij geholpen om een 0 toe te voegen als er maar 1 getal voor het '-' staat
```javascript
// Main function
function main() {
	console.log(changeData(geboortedata))
}

function changeData(array) {
	var resultArray =  array.map(el => {
    el = el.replace(/\//g, '-')

    if(el.endsWith('19')) el = ''

    el = el.split("-")
    if (el[0].length == 1) {
      el[0] = "0"+el[0];

    if (el[1].length == 1) {
      el[1] = "0"+el[1];

    }
    }

    return el;
  })

  return resultArray;
}

main();

```

Vervolgens wilde ik er nog voor zorgen dat wanneer de laatste twee getallen meer dan twee getallen zijn, alle getallen voor de laatste twee verwijderd worden. Ik wist niet precies hoe dit moest, maar heb opgezocht dat het met .slice moest. Dit heb ik eerst getest op een simpele string

```javascript
const test = "Kimmetje".slice(-2)

console.log(test) 
//"je"
```

Dit heb ik daarna in mijn eigen code toegepast, zo is mijn uiteindelijke code 

```javascript
let geboortedata = `GEBOORTEDATA`
    .split("\n");

// Main function
function main() {
	console.log(changeData(geboortedata))
}

function changeData(array) {
  return array.map(el => {
    el = el.replace(/\//g, "-")

    if(el.endsWith("19")) el = ""

    el = el.split("-")
    if (el[0].length == 1) {
      el[0] = "0"+el[0];

    if (el[1].length == 1) el[1] = "0"+el[1];

    if (el[2].length > 2) el[2] = el[2].slice(-2);
    }

    return el;
  })

}

main();
```

Naast de geboortedata heb ik ook nog de oogkleuren opgeschoond, omdat ik nu al geoefend had met de geboortedatums lukte mij dit al veel beter. Bij de enquête moest dit in hexwaardes worden ingevuld, maar er zat veel variatie met of er een ‘#’ voor stond of niet en soms hadden mensen ook de kleuren gewoon uitgeschreven. Dit is mijn code

<details>
<summary>Alle data</summary>

```javascript
let oogkleur = `#3d9f54
#2271b3
#634e34
#778899
#633616
#18622F
#BCBDD0
777a6e
#33472e

#5B716E
#9FC0C6
39302b
#936A44
#0000ff
6E9E9B
#1EADF4
#9CA89C
#5d9b9b

#45322e
#d2691e
b0c1db
ADD8E6
Bruin
#2A170E
#B0E0E6
#008080
#653024
#386373
#588b96
B5651D
Groen, grijs
#27ae60
#170d03
58737E
#3baaff
#433533
8B4513
#00c750
a85418
0c5b00
#896b1f
#00
471206
201815
#3CA130
#593900
503b38
#81724b
#663300
#008080
595967
#3783af
#38425B
#0000ff

#4A3225
#567787
#518b94
#2e2108
4081aa
#3C0D0D
#A52A2A
#2271b3
#008080

Ff5733
#654321
#6B8C21
#3d671d
#657886
8B572A
#8f6e1a
776536
#8B4513
497DB0
#544832
#53472f
#595c55
#301c0f
#8b4513`
```

</details>


```javascript
let oogkleur = `OOGKLEUR IN HEX`
    .split("\n");


// Main function
function main() {
	console.log(changeData(oogkleur))
}

function changeData(array) {
	return array.map(el => {
    el = el
      .toUpperCase()
      .replace("#", "")

    if(el.length !== 6) el = ""

    return el;
  })

}

main();
```

Wat ik hier heb gedaan is eerst weer splitten op enters, daarna heb ik de data aangepast. Zo heb ik eerst alles in hoofdletters gedaan (staat netter) en de ‘#’ vervangen door niks (oftewel hekjes weghalen). Daarnaast heb ik gezegd dat als de lengte van de waarde niet precies 6 is, dat de waarde dan leeg moet worden. 

## Vrij 08-11
Vandaag heb ik nog geprobeerd om mijn code meer functional te maken, door de code in meerdere functies te schrijven. Dit is na veel proberen uiteindelijk gelukt
```javascript
let geboortedata = `GEBOORTEDATA`
    .split("\n");


// Main function
function main(data) {
  return data.map((el) => {
    el = replaceElements(el)
    el = makeSameDataStructure(el)

    return el;
  })
}

// replaceElements function
function replaceElements(el) {
  el = el.replace(/\//g, "-")

  if(el.endsWith("19")) el = ""

  return el;
}

// replace makeSameDataStructure function
function makeSameDataStructure(el) {
  el = el.split("-")
  if (el[0].length == 1) {
    el[0] = "0"+el[0];

  if (el[1].length == 1) el[1] = "0"+el[1];

  if (el[2].length > 2) el[2] = el[2].slice(-2);
  }

  el = el.join().replace(/\,/g, "-")

  return el;
}

console.log(main(geboortedata))

```