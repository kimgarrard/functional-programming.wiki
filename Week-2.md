## Ma 11-11
Vandaag hadden we eerst een gastcollege in Amsterdam. Hierbij waren we twee gastsprekers, onder andere het proces van een datavisualisatie en leuke voorbeelden kwamen naar voren. 

Daarna zaten we weer in onze klas en hebben we een lang college van D3 gekregen. Ik ben begonnen met de [introductie](https://d3js.org/#introduction) van d3 te lezen. Daarna heb ik op YouTube een [tutorial](https://www.youtube.com/watch?v=-RQWC4I2I1s&list=PL9yYRbwpkykvOXrZumtZWbuaXWHvjD8gi&index=4) gevolgd, ik heb de code in vizhub geschreven. 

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

Dit heb ik gedaan om even te oefenen met D3, er worden nu 3 cirkels in de svg gemaakt. 