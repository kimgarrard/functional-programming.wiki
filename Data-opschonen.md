Het opschonen van data in javascript is een opdracht, hier hebben we meerdere lessen in gehad en al snel ben ik begonnen met oefenen. Dit bleek echter lastiger dan ik dacht: ik kon het steeds goed volgen bij de uitleg, maar als ik het zelf moest doen vond ik het enorm moeilijk. 

# Geboortedata
Stap voor stap de dingen die ik in de geboortedata (uit de enquête) wil opschonen:
- [ ] forEach vervangen door .map
- [ ] Vervang alle '/' met '-'.
- [ ] Wanneer laatste twee cijfers hoger zijn dan 05, maak dan de array '' (leeg). 
- [ ] Wanneer de cijfers voor de '/' (xx/xx/1999), de x in dit geval, uit 1 cijfer bestaat, zet er dan een 0 voor.
- [ ] Wanneer de laatste cijfers (01/01/xxxx) uit meer dan twee cijfers bestaan, verwijder dan de voorste cijfers totdat de laatste twee over blijven. 
- [ ] Vervang alle lege arrays met 'null'
- [ ] Omschrijven in functies en functional programming

## Di 05-11
Ik ben begonnen met een simpel voorbeeld (nog zonder de data van de enquête)

```javascript
let mijnNaam = "Kim Garrard"
    .split(" ")

console.log(mijnNaam) 
//["Kim", "Garrard"]

let mijnNaamTwee = "Kim Garrard"
    .split(" ")[0]
    .replace("Kim", "Kimmie")

console.log(mijnNaamTwee) 
//"Kimmie"
```

Hier maak ik eerst aparte arrays aan met split. Vervolgens heb ik mijn voornaam veranderd aan de hand van replace. 

Hierna wilde ik meer oefenen door aan de slag te gaan met de data van de enquete, ik wilde bij de geboortedata alle mensen die ingevuld hadden dat ze in 2019 geboren zijn veranderen in 'geen antwoord'. 
Ik ben begonnen met de data uit de kolom te copy pasten

<details>
<summary>Alle data</summary>

```javascript
let geboortedata = `06-04-00
01-04-00
27-08-95
08-03-00
09-05-96
08-07-97
07-04-95
23-10-96
25-03-19

24-03-97
29-08-93
02-02-97
28-05-00
09-12-19
15-03-91
06-04-96
23-07-95
21-05-97

02-10-95
27-07-97
21-09-99
05-10-94
09-01-93
15-10-98
16-07-98
03-07-98
10-02-97
11-12-97
17-08-95
01-06-97
12-04-95
16-09-96
11-12-93
28-11-97
20-11-95
11-04-94
25-11-96
11-04-98
27-03-98
23-05-97
29-08-94
07-02-93
28-09-96
05-07-94
11-07-98
31-07-97
03-11-97
12-09-97
20-03-99
29-07-90
16-03-98
23-11-95
04-07-98
13-04-96
27-01-97
25-11-98
27-01-19
01-04-19
24-01-95
11-01-99
17-10-96
12-05-19
01-08-19
17-07-99
07-05-00
18-08-00
08-11-19
30-07-97
01-03-95
08-10-99
06-07-97
29-10-94
1/1/0001
03-09-92
09-04-19
29-04-97
02-01-97
02-12-98

08-01-96`
```

</details>

```javascript
let geboortedata = `GEBOORTEDATA KOLOM`
    .split("\n")
    // .replace("00", "HA")

console.log(geboortedata)
```

Hierna heb ik gesplit op enters, zodat alle geboortedata in een losse array staan. Vervolgens wilde ik getallen replacen, maar dat lukte niet op deze manier. Daarom heb ik een forEach loop gebruikt. Coen heeft mij hierbij geholpen, met het meegeven van de parameters.  

```javascript
geboortedata.forEach(function(element, c) {
  if(element === '29-10-94') geboortedata[c] = 'OK'
  console.log(element);
});

console.log(geboortedata)
```

Door een forEach loop te gebruiken is het uiteindelijk gelukt om iets te vervangen. Verder zag ik dat er een datum anders was geschreven, deze heb ik omgeschreven. 

```javascript
geboortedata.forEach(function(element, c) {
  if(element === '1/1/0001') geboortedata[c] = '01-01-01'
  console.log(element);
});

console.log(geboortedata)
```
Hoe ik dat hier heb gedaan is een beetje omslachtig, aangezien het ook met de .replace had gekund. Daarna ben ik verder gegaan met alle geboortedata, ik wilde de laatste twee getallen veranderen. Het lukte me alleen niet om die te pakken, ik dacht dat dit met .indexOf of .slice zou kunnen. Ik heb de documentatie wel gelezen op MDN maar ik kwam er nog niet helemaal uit (zoals je ziet). 

```javascript
geboortedata.forEach(function(element, c) {
geboortedata[0] = geboortedata[0].slice(0, geboortedata[0].indexOf(“00)) + “TEST”
});

console.log(geboortedata)
```

Dit is wat ik geprobeerd had, maar dit is nog niet gelukt. Hier wil ik morgen verder meer gaan. 

## Wo 06-11
In slack heb ik eerst [dit document](https://docs.google.com/presentation/d/1ynCL4B4DyQ65V3cvjfZvbT2a9YrITbhUUUICoOjAP4c/edit#slide=id.g7081ab7627_0_38) goed bekeken, deze vond ik echt heel handig! Omdat ik dit document had gelezen en alles nu beter snapte, is het me al snel gelukt om de array te veranderen als de geboortedatum eindigt met 19. 

```javascript
geboortedata.forEach(function(element, c) {
  if(element.endsWith('19')) geboortedata[c] = ''
  console.log(element);
});

console.log(geboortedata)
```

Wat ik alleen wil is iets schrijven met een if, wanneer de laatste twee getallen hoger zijn dan .., replace de array dan met ''. Ook zijn er nog veel meer dingen die ik aan wil passen, zo had iemand een geboortdatum anders opgeschreven (1/1/0001). Ik wil er ook voor zorgen dat dit aangepast wordt, hier ga ik morgen mee verder. 

## Do 07-11
Ik ben begonnen met het vervangen van de '/' met de '-'. Op internet heb ik gezocht hoe je de '/' kunt vervangen. Eerst had ik het letterlijk met '/' gedaan, maar toen werd alleen de eerste vervangen. Door de /g te gebruiken werd het wel overal toegepast, Manouk had deze tip gegeven. 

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

Hierna ben ik mijn code in Atom gaan schrijven (in plaats van in codepen) en heb ik de code in functies opgeschreven. De structuur heb ik van de codepen van Robert. Nadat dit gelukt was, wilde ik ook nog de '1-1-0001' datum fixen. Dit wilde ik doen door er '01-01-01' van te maken. Dit wilde ik niet alleen voor deze specifiek schrijven, maar voor in het algemeen. Ik wilde ervoor zorgen dat de structuur van de datum altijd xx-xx-xx zou worden. 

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

Stap voor stap de dingen die ik in de geboortedata (uit de enquête) wil opschonen:
- [x] forEach vervangen door .map
- [x] Vervang alle '/' met '-'.
- [ ] Wanneer laatste twee cijfers hoger zijn dan 05, maak dan de array '' (leeg). (nu leeg wanneer laatste getallen '19' zijn)
- [x] Wanneer de cijfers voor de '/' (xx/xx/1999), de x in dit geval, uit 1 cijfer bestaat, zet er dan een 0 voor.
- [x] Wanneer de laatste cijfers (01/01/xxxx) uit meer dan twee cijfers bestaan, verwijder dan de voorste cijfers totdat de laatste twee over blijven. 
- [ ] Vervang alle lege arrays met 'null'
- [x] Omschrijven in functies en functional programming

# Oogkleur (hexwaardes)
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

# Foto's over de wereld
Ook de data voor mijn visualisatie heb ik uiteindelijk een klein beetje opgeschoond. Dit heb ik ten eerste gedaan door de data mooier te maken, dat er elke keer gelijk de value achter het onderwerp komt te staan. Hiervoor heb ik de code van Laurens gebruikt

```javascript
function cleanData(data){
   let result = {}
   Object.entries(data)
    	.map(([key, propValue]) => { 		
	    result[key] = propValue.value
  	})
   return result
}
```

Daarnaast heb ik ook van de afbeeldingen alle 'http' vervangen door 'https'

```javascript
//Vervang 'http' door 'https'
function changeImageURL(results){
  results.map(result => {
    result.img = result.img.replace('http', 'https')
  })    
  return results
}
```

Verder heb ik ook de data getransformeerd, aan de hand van de code van Laurens. Ik heb gesorteerd op type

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