Het opschonen van data in javascript is een opdracht, hier hebben we meerdere lessen in gehad en al snel ben ik begonnen met oefenen. Dit bleek echter lastiger dan ik dacht: ik kon het steeds goed volgen bij de uitleg, maar als ik het zelf moest doen vond ik het enorm moeilijk. 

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

Door een forEach loop te gebruiken is het uiteindelijk gelukt om iets te vervangen. Verder zag ik dat er een datum anders was geschreven, deze heb ik omgeschreven. 

```javascript
geboortedata.forEach(function(element, c) {
  if(element === '1/1/0001') geboortedata[c] = '01-01-01'
  console.log(element);
});

console.log(geboortedata)
```
Hoe ik dat hier heb gedaan is een beetje omslachtig, aangezien het ook met de .replace had gekund. Daarna ben ik verder gegaan met alle geboortedata, ik wilde de laatste twee getallen veranderen. Het lukte me alleen niet om die te pakken, ik dacht dat dit met .indexOf of .slice zou kunnen. Ik heb de documentatie wel gelezen op MDN maar ik kwam er nog niet helemaal uit. 

```javascript
geboortedata.forEach(function(element, c) {
geboortedata[0] = geboortedata[0].slice(0, geboortedata[0].indexOf(“00)) + “TEST”
});

console.log(geboortedata)
```

Dit is wat ik geprobeerd had, maar dit is nog niet gelukt. Hier wil ik morgen verder meer gaan. 

## Wo 06-11
In slack heb ik eerst [dit document](https://docs.google.com/presentation/d/1ynCL4B4DyQ65V3cvjfZvbT2a9YrITbhUUUICoOjAP4c/edit#slide=id.g7081ab7627_0_38) goed bekeken, deze vond ik echt heel handig! Omdat ik dit document had gelezen en alles nu beter snapte, is het me al snel gelukt om de array te veranderen als de geboortedatum eindigt met 19. 

```bash
geboortedata.forEach(function(element, c) {
  if(element.endsWith('19')) geboortedata[c] = ''
  console.log(element);
});

console.log(geboortedata)
```

Wat ik alleen wil is iets schrijven met een if, wanneer de laatste twee getallen hoger zijn dan .., replace de array dan met ''. Ook zijn er nog veel meer dingen die ik aan wil passen, zo had iemand een geboortdatum anders opgeschreven (1/1/0001). Ik wil er ook voor zorgen dat dit aangepast wordt, hier ga ik morgen mee verder. 

## Do 07-11
Ik ben begonnen met het vervangen van de '/' met de '-'. Op internet heb ik gezocht hoe je de '/' kunt vervangen. Eerst had ik het met '/' gedaan, maar toen werd alleen de eerste vervangen. Door de /g te gebruiken werd het wel overal toegepast. 

```bash
geboortedata.forEach(function(element, c) {
  geboortedata[c] = element.replace(/\//g, '-')
  if(element.endsWith('19')) geboortedata[c] = ''
});
```

Hierna heb ik de forEarch functie vervangen met .map. Dit lukte eerst nog niet, maar uiteindelijk kwam ik erachter dat je dan een nieuwe variabele aan moet maken en return moet gebruiken. 
```bash
let newArray = geboortedata.map(el => {
  return el.replace(/\//g, '-')
  console.log(el)
});

console.log(newArray)
```

Daarna heb ik 
```bash
let newArray = geboortedata.map(el => {
  return el.replace(/\//g, '-')
  if(el.endsWith('19')) el = ''
  
  return el;
});

console.log(newArray)
```