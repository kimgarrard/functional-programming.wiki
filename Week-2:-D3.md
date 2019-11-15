## Ma 11-11
Vandaag hadden we eerst een gastcollege in Amsterdam. Hierbij waren we twee gastsprekers, onder andere het proces van een datavisualisatie en leuke voorbeelden kwamen naar voren. 

Daarna zaten we weer in onze klas en hebben we een lang college van svg en D3 gekregen. We begonnen met svg, waarbij we uiteindelijk de opdracht kregen om een tekening met svg in html te maken. Mijn tekening zag er uiteindelijk zo uit

<img width="350" alt="SVG" src="https://user-images.githubusercontent.com/43337685/68746088-22143780-05f8-11ea-9e37-0df7c578288c.png">

Daarna ging het college verder over D3. Ik ben begonnen met de [introductie](https://d3js.org/#introduction) van d3 te lezen. Daarna heb ik op YouTube een [tutorial](https://www.youtube.com/watch?v=-RQWC4I2I1s&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=4) gevolgd, ik heb de code in vizhub geschreven. 

```javascript
import { select } from "d3";

const svg = select("svg");
	
const circle = svg.append("circle");
circle.attr("r", 200)
```

Bovenstaande code is de javascript code. In de index.html heb ik de unpkg d3 in mijn script tag gezet en een svg aangemaakt. Verder heb ik ook een bundle.js, deze werd automatisch aangemaakt door vizhub. Verder wordt hier een circle aangemaakt in de svg, met een straal van 200. 

## Di 12-11
Vandaag hadden we eerst een [college](https://docs.google.com/presentation/d/1CXUf26t2VgSC36BENK5U2SON_1SnYIA2KCamZ9M54vs/edit) van Danny over D3, deze vond ik heel fijn! Daarna ben ik nog even verder gegaan met de tutorial van gister

```javascript
import { select } from "d3";

const svg = select("svg");
	
//parseFloat() maakt van een string een nummer
//parseFloat() schrijf je in het kort met '+'
const width = +svg.attr("width");
const height = +svg.attr("height");

const circle = svg.append("circle")
  .attr("r", height / 2)
	.attr("cx", width / 2)
	.attr("cy", height / 2)
	.attr("stroke", "orange")
	.attr("fill", "yellow");

const eyeSpacing = 100;
const eyeYOffset = 70;

const leftEye = svg.append("circle")
  .attr("r", 30)
	.attr("cx", width / 2 - eyeSpacing)
	.attr("cy", height / 2 - eyeYOffset)
	.attr("fill", "black");

const rightEye = svg.append("circle")
  .attr("r", 30)
	.attr("cx", width / 2 + eyeSpacing)
	.attr("cy", height / 2 - eyeYOffset)
	.attr("fill", "black");
```

Dit heb ik gedaan om even te oefenen met D3, er worden nu 3 cirkels in de svg gemaakt. Daarna heb ik nog een [tutorial](https://www.youtube.com/watch?v=IyIAR65G-GQ&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=12) gedaan, deze gaat over enter, exit en update.

<details>
 <summary>Deel 1 - enter&update</summary>

```javascript
import { select, range } from "d3";

const svg = select("svg");
	
//parseFloat() maakt van een string een nummer
//parseFloat() schrijf je in het kort met '+'
const width = +svg.attr("width");
const height = +svg.attr("height");

const makeFruit = type => ({type});

//range() maakt een array en met .map loop je hier doorheen
const fruits = range(5)
	.map(() => makeFruit("apple"));

//met enter vul je hier de array fruits met circels
svg.selectAll('circle').data(fruits)
	.enter().append('circle')
                //d = data, i = index
		.attr('cx', (d, i) => i * 120 + 60)
		.attr('cy', height / 2)
		.attr('r', 50)
		.attr('fill', '#c11d1d')

console.log(fruits)

//een appel eten, pop() haalt er eentje weg
fruits.pop();

svg.selectAll('circle').data(fruits)
	.exit().remove()

console.log(fruits)
```

In de comments heb ik voor mezelf opgeschreven wat er gebeurt. Naast enter en exit heb je ook nog update
</details>

```javascript
import { select, range, scaleOrdinal } from "d3";

const svg = select("svg");
	
//parseFloat() maakt van een string een nummer
//parseFloat() schrijf je in het kort met '+'
const width = +svg.attr("width");
const height = +svg.attr("height");

const colorScale = scaleOrdinal()
	.domain(['apple', 'lemon'])
	.range(['#c11d1d', '#eae600']);

const radiusScale = scaleOrdinal()
	.domain(['apple', 'lemon'])
	.range([50, 30]);

const render = (selection, {fruits}) => {
	const circles = selection.selectAll('circle')
  	.data(fruits);
  
  	circles
                //met enter vul je hier de array fruits met cirkels
		.enter().append('circle')
    	                //d = data, i = index
			.attr('cx', (d, i) => i * 120 + 60)
			.attr('cy', height / 2);
  	//door circles te gebruiken, wordt 'update' gebruikt
  	circles
			.attr('r', d => radiusScale(d.type))
			.attr('fill', d => colorScale(d.type));
  
    circles
      //exit haalt alles uit de DOM wat niet 'gevuld' is
      .exit().remove();
}

const makeFruit = type => ({type});
//range() maakt een array en met .map loop je hier doorheen
const fruits = range(5)
	.map(() => makeFruit("apple"));

render(svg, {fruits});

//een appel eten, pop() haalt er eentje weg
setTimeout(() => {
	fruits.pop();
	render(svg, {fruits});
}, 1000)

//een appel vervangen door een citroen
setTimeout(() => {
	fruits[2].type = 'lemon';
	render(svg, {fruits});
}, 2000)
```

De uiteindelijke code, hier is de code meer omgeschreven in functies en wordt ook de nieuwe data (lemon) geüpdated.

### Tegenvaller 
Nadat ik geoefend had met D3, wilde ik beginnen met mijn datapunten in een map plotten met D3. Laurens had hier een mooi voorbeeld van, maar toen ik mijn eigen querie hierin zette liep ik tegen een behoorlijk groot probleem aan. Ik kwam er namelijk achter dat er honderden of duizenden objecten preciés dezelfde longitude en latitude hebben, waardoor de punten op de kaart helemaal niet verspreid waren. 

<img width="350" alt="KaartD3" src="https://user-images.githubusercontent.com/43337685/68757997-3adb1800-060d-11ea-939b-44ce1844fa85.png">

<img width="350" alt="Kaart" src="https://user-images.githubusercontent.com/43337685/68757826-e6379d00-060c-11ea-939e-8d6faf8704ae.png">

Links zie je de kaart in D3 met witte punten, rechts in google my maps (csv geüpload). 

Eerst wilde ik het uitfilteren met javascript (later bedacht ik me dat dat geen zin had). Dit heb ik eerst geoefend in codepen, na veel opzoeken was het uiteindelijk gelukt

```javascript
let names = ["Kim", "Tom", "Lisa", "Kim"]

let namesUnique = Array.from(new Set(names));

console.log(namesUnique) //["Kim", "Tom", "Lisa"];
```

Het enige probleem is dat het niet werkte met objecten (zie code hieronder), vanwege de 'array.from' denk ik. Hier wil ik morgen mee verder gaan. 

<details>
<summary>Code</summary>

```javascript
let names = [
	{
		name: 'Kyle',
		occupation: 'Fashion Designer'
	},
	{
		name: 'Liza',
		occupation: 'Web Developer'
	},
	{
		name: 'Emily',
		occupation: 'Web Designer'
	},
	{
		name: 'Melissa',
		occupation: 'Fashion Designer'
	},
	{
		name: 'Tom',
		occupation: 'Web Developer'
	}
];

let namesUnique = Array.from(new Set(namen.occupation));

console.log(namesUnique);
```

</details>

## Wo 13-11
Vandaag bedacht ik me dat het opschonen met javascript helemaal geen zin heeft, omdat binnen de 10.000 objecten er alsnog maar een aantal plekken zijn (waardoor het alsnog niet verspreid is). Ik wilde het dus in SPARQL aanpassen en filteren op unieke longitude en latitudes. Dit heb ik zelf al wel geprobeerd met onder andere GROUP BY en DISTINCT, maar helaas was dat me zelf nog niet gelukt (achteraf blijkt dat ik er best dichtbij was). 

<details>
<summary>Zelf geoefend - SPARQL</summary>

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

SELECT ?title (SAMPLE(?cho) as ?cho) (SAMPLE(?typeLabel) as ?typeLabel) (SAMPLE(?img) as ?img) (SAMPLE(?placeName) as ?placeName) (SAMPLE(?lat) as ?lat) (SAMPLE(?long) as ?long) WHERE {
  <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .
  
  ?cho dc:title ?title .
  ?cho edm:isShownBy ?img .
  ?cho dct:spatial ?place .
  ?place skos:prefLabel ?placeName . 
  ?place skos:exactMatch/wgs84:lat ?lat .
  ?place skos:exactMatch/wgs84:long ?long .
  ?place skos:exactMatch/gn:parentCountry ?land .
  ?land gn:name ?landLabel .
  
} GROUP BY ?title 
LIMIT 5
```

</details>

Ivo zei dat het niet echt mogelijk was om te filteren op longitude en latitude, maar dat het wel kan op land. Hij heeft uiteindelijk een query geschreven die per land één foto ophaalt. 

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

# een foto per land (met type, img, lat en long van de plaats
SELECT  (SAMPLE(?cho) AS ?cho) 
	(SAMPLE(?title) AS ?title) 
        (SAMPLE(?typeLabel) AS ?type) 
        (SAMPLE(?img) AS ?img) 
        (SAMPLE(?lat) AS ?lat)
        (SAMPLE(?long) AS ?long)
        ?landLabel 

WHERE {
  # vind alleen foto's
  <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
  ?type skos:prefLabel ?typeLabel .   
  ?cho edm:object ?type .

  ?cho edm:isShownBy ?img .
  ?cho dc:title ?title .

  # vind bij de objecten het land
  ?cho dct:spatial ?place .
  ?place skos:exactMatch/gn:parentCountry ?land .
  # ?place skos:prefLabel ?placeName .
  ?land gn:name ?landLabel .
  
  # vind bij de plaats van de foto de lat/long
  ?place skos:exactMatch/wgs84:lat ?lat .
  ?place skos:exactMatch/wgs84:long ?long .      

} GROUP BY ?landLabel
ORDER BY ?landLabel
```

Hierna ben ik weer verder gegaan in D3, als basis heb ik de code van de wereldkaart van Laurens gebruikt. Nadat ik mijn query erin had gezet, wilde ik in plaats van circles als points images hebben. Hier ben ik zo ongeveer de hele dag mee bezig geweest en ik heb heel veel geprobeerd. 

```javascript
import { select, json, geoPath, geoNaturalEarth1 } from 'd3';
import { feature } from 'topojson';

const query = `QUERY`
//Please use your own endpoint when using this 
const endpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-06/sparql"

const svg = select('svg')
//const img = select('img')
const circleDelay = 10
const circleSize = 8
const projection = geoNaturalEarth1()
const pathGenerator = geoPath().projection(projection)

setupMap()
drawMap()
plotLocations()        

function setupMap(){
  svg
    .append('path')
    .attr('class', 'sphere')
    .attr('d', pathGenerator({ type: 'Sphere' }))
}

function drawMap() {
  d3.json('https://unpkg.com/world-atlas@1.1.4/world/110m.json').then(data => {
    const countries = feature(data, data.objects.countries);
    svg
      .selectAll('path')
      .data(countries.features)
      .enter()
      .append('path')
      .attr('class', 'country')
      .attr('d', pathGenerator)
  })
}

function plotLocations() {
  fetch(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(data => data.json())
  	.then(json => json.results.bindings)
    .then(results => {
    //TODO: clean up results in separate function
    	results.forEach(result => {
        result.lat = Number(result.lat.value)
        result.long = Number(result.long.value)
      })    
    	console.log(results)
      
    svg
        .selectAll('circles')
        .data(results)
        .enter()
        .append('image')
        //.attr('class', 'images')
        .attr('cx', function(d) {
          return projection([d.long, d.lat])[0]
        })
        .attr('cy', function(d) {
          return projection([d.long, d.lat])[1]
        })
        .attr('r', '5px')
        .attr('xlink:href', 'http://lorempixel.com/200/200/')
        .attr('width', 200)
        .attr('height', 200)
        // .attr(img.src="src=https://collectie.wereldculturen.nl/cc/imageproxy.ashx?server=localhost&port=17581&filename=images/Images/TM//tm-20000161.jpg")
    	// //Opacity is quite heavy on the rendering process so I've turned it off	
    	//.attr('opacity', .5)
    	// .transition()
    	// .delay(function(d, i) { return i * circleDelay; })
    	// .duration(1500)
    	// .ease(d3.easeBounce)
    	// .attr('r', circleSize+'px')
  })
}
```

Hier heb ik in plaats van een <circle> een <image> in de svg geplaatst met .append. Deze heb ik hier als test even een directe image source gegeven (in plaats van uit de data). De images worden wel weergegeven, alleen ze worden niet op de goede plek gezet. Hierom ging ik heel lastig denken, dat ik de image moest linken aan de circles. Zo kwam ik uiteindelijk op [deze bron](http://plnkr.co/edit/4sQSQ0ChpJon4OwY2Ag1?p=preview), waarbij er patterns worden aangemaakt met de images erin. Deze worden vervolgens vanuit de circels weer aan elkaar gelinkt. Dit werkte alleen helaas niet (ik heb de code gekopiëerd vanaf de plotLocations() functie)

```javascript
function plotLocations() {
  fetch(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(data => data.json())
    .then(json => json.results.bindings)
    .then(results => {
    //TODO: clean up results in separate function
    	results.forEach(result => {
        result.lat = Number(result.lat.value)
        result.long = Number(result.long.value)
      })    
    	console.log(results)
      
    results.forEach(function(d, i) {
    defs
    	   .selectAll('patterns')
           .data(results)
           .enter()
    	   .append('svg:pattern')
           .append("svg:image")
           .attr("id", "foto" + i)
    	   .attr('xlink:href', "https://collectie.wereldculturen.nl/cc/imageproxy.ashx?server=localhost&port=17581&filename=images/Images/TM//tm-20000161.jpg")
           .attr("width", 50)
    	   .attr("height", 50)
    	   .attr("x", 0)
           .attr("y", 0);
    
     svg
    	//.attr("xlink:href", d.img)
        .selectAll('circles')
        .data(results)
        .enter()
        .append('circle')
	  //.attr('class', 'images')
          .attr('cx', function(d) {
            return projection([d.long, d.lat])[0]
          })
          .attr('cy', function(d) {
            return projection([d.long, d.lat])[1]
          })
          .attr('r', '5px')
          .style("fill", "url(#foto" + i + ")")

          //.attr('xlink:href', 'http://lorempixel.com/200/200/')
          //.attr('width', 50)
          //.attr('height', 50)
    })
  })
}
```

Uiteindelijk heb ik het aan Laurens gevraagd en heeft hij mij geholpen, ik bleek eigenlijk al vrij dichtbij te zitten. Ik moest wel een element <image> appenden, alleen moest ik dan de coördinaten veranderen door de 'c' ervoor weg te halen (cx, cy). Achteraf is dit heel logisch, alleen waar ik tegen aan liep was dat ik niet wist dat een image een x en een y kon hebben. 

```javascript
svg
        .selectAll('circle')
        .data(results)
        .enter()
        .append('image')
    		.attr("class", "nodes")
    		.attr("xlink:href", d => d.img)
        .attr('class', 'images')
        .attr('x', function(d) {
          return projection([d.long, d.lat])[0]
        })
        .attr('y', function(d) {
          return projection([d.long, d.lat])[1]
        })
```

## Do 14-11
Vandaag ben ik begonnen met wat css dingetjes en heb ik mijn wiki en readme bijgewerkt. Daarna heb ik mijn data meer omgeschreven aan de hand van de voorbeelden van Laurens, waardoor ik niet steeds .value hoef op te schrijven.

```javascript
//functies setupMap() en drawMap() van Laurens
//https://beta.vizhub.com/Razpudding/6b3c5d10edba4c86babf4b6bc204c5f0
setupMap()
drawMap()
data()

//Alle data functies aanroepen
//Code opzet van Laurens
//Function changeImageURL() en plotImages() zelf toegevoegd
//https://beta.vizhub.com/Razpudding/2e039bf6e39a421180741285a8f735a3
async function data() {
  let data = await loadJSONData(endpoint, query)
  //pas werken met data wanneer data is omgezet in json
  data = data.map(cleanData)
  data = changeImageURL(data)
  //code van Laurens, aangepast naar type
  // data = transformData(data)
  console.log(data)
  data = plotImages(data)
}

//Code van Laurens
//Data wordt geladen en omgezet in json
function loadJSONData(url, query){
  return json(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(data => data.results.bindings)
}

//Code van Laurens, parameter (data) aangepast
//This function gets the nested value out of the object in each property in our data
function cleanData(data){
   let result = {}
    Object.entries(data)
    	.map(([key, propValue]) => {
	    result[key] = propValue.value
  	})
   return result
}
```

Verder heb ik ook een functie geschreven die ervoor zorgt dat voor alle afbeeldingen niet 'http' maar 'https' hebben. 

```javascript
//Vervang 'http' door 'https'
function changeImageURL(results){
  results.map(result => {
    result.img = result.img.replace('http', 'https')
  })    
  return results
}
```

Verder hadden we vandaag conceptpresentatie, deze ging voor mijn gevoel wel goed. Cindy leek ook enthousaist. Hierna ben ik weer verder gegaan en heb ik alles afgemaakt. Ook heb ik de data getransformeerd, aan de hand van de code van Laurens. Ik heb gesorteerd op type

```javascript
//Nest the data per type
function transformData(source){
  let transformed = d3.nest()
     .key(function(d) { return d.type; })
     .entries(source);
  transformed.forEach(type => {
     type.amount = type.values.length
  })
  return transformed
}
```