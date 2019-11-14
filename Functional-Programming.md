Het vak wat wij deze twee weken volgen heet functional programming. Voor deze week wist ik eigenlijk niet echt wat hiermee bedoeld werd, maar gedurende deze week is het mij duidelijker geworden. 

## Betekenis Functional Programming
Voor mijn gevoel gaat functional programming over het zo klein en effectief mogelijk opschrijven van code. Nooit dingen dubbel opschrijven, goeie benamingen (van onder andere functies en variabelen) en code algemeen schrijven zodat dit op verschillende dingen toepasbaar is. Door functional programming kan je eigenlijk uiteindelijk je code laten lezen als een zin, het wordt leesbaarder. Daarnaast is het bij functional programming ook de bedoeling dat alles in aparte functies staat, waarbij elke functie maar één ding doet. Zo zorg je voor meer overzicht. 

## Toepassen
Ik heb zelf geprobeerd om zoveel mogelijk functional te schrijven, dit heb ik gedaan door veel dingen uit dit bestand te gebruiken: 
[Functional Programming](https://docs.google.com/presentation/d/1ynCL4B4DyQ65V3cvjfZvbT2a9YrITbhUUUICoOjAP4c/edit#slide=id.g7081ab7627_0_38).

<details>

<summary>Geboortedata opgeschoond</summary>

Onderstaande code is de code die ik heb geschreven om de geboortedata op te schonen. Deze heb ik zoveel mogelijk functioneel gemaakt (niet optimaal), door alles in verschillende codes te schrijven. 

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

// makeSameDataStructure function (xx-xx-xx)
function makeSameDataStructure(el) {
  el = el.split("-")
  //dankzij hulp van Laurens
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
</details>

Verder heb ik ook mijn code voor mijn visualisatie zoveel mogelijk functioneel gemaakt, dit heb ik onder andere gedaan door alles in verschillende functies te schrijven. Daarnaast heb ik geprobeerd alles zo kort mogelijk te schrijven en zijn er meerdere functies die je op andere data ook toe kunt passen. 

<details>

<summary>Code Datavisualisatie D3</summary>

```javascript
import { select, json, geoPath, geoNaturalEarth1 } from 'd3';
import { feature } from 'topojson';

const query = `QUERY`

const endpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-06/sparql"

const svg = select('svg')
const projection = geoNaturalEarth1()
const pathGenerator = geoPath().projection(projection)

//functies setupMap() en drawMap() van Laurens
setupMap()
drawMap()
data()

//Alle data functies aanroepen
//Code van Laurens
async function data() {
  let data = await loadJSONData(endpoint, query)
  //pas werken met data wanneer data is omgezet in json
  data = data.map(cleanData)
  data = changeImageURL(data)
  console.log(data)
  data = plotImages(data)
}

//Code van Laurens
//Load the data and return a promise which resolves with said data
function loadJSONData(url, query){
  return json(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(data => data.results.bindings)
}

//Code van Laurens
//This function gets the nested value out of the object in each property in our data
function cleanData(data){
   let result = {}
    Object.entries(data)
    	.map(([key, propValue]) => { 		
	    result[key] = propValue.value
  	})
   return result
}

//Vervang 'http' door 'https'
function changeImageURL(results){
  results.map(result => {
    result.img = result.img.replace('http', 'https')
  })    
  return results
}

function setupMap(){
  svg
    .append('path')
      .attr('class', 'sphere')
      .attr('d', pathGenerator({ type: 'Sphere' }))
}

function drawMap() {
  json('https://unpkg.com/world-atlas@1.1.4/world/110m.json').then(data => {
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

function plotImages(data) {
    svg
      .selectAll('imageDiv')
      .data(data)
      .enter()
      //dankzij hulp van Laurens
      .append('image')
        .attr("xlink:href", d => d.img)
        .attr('class', 'images')
        .attr('x', function(d) {
          return projection([d.long, d.lat])[0]
        })
        .attr('y', function(d) {
          return projection([d.long, d.lat])[1]
        })
}
```
</details>

## Mijn mening
Ik denk dat functional code kunnen schrijven echt heel handig is. Je code wordt veel leesbaarder en het is heel handig wanneer je je functies vaker kunt gebruiken.

