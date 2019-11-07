Een opdracht voor vrijdag is het opschonen van de data in javascript, hier hebben we meerdere lessen in gehad en al snel ben ik begonnen met oefenen. Dit bleek echter lastiger dan ik dacht: ik kon het steeds goed volgen bij de uitleg, maar als ik het zelf moest doen vond ik het enorm moeilijk. 

Ik ben begonnen met een simpel voorbeeld, 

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