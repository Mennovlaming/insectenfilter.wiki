# Week 5

In week 5 hebben we grote stappen gezet, het design begon een vaste vorm aan te nemen en ook op technisch gebied hadden we functies die op elkaar aansloten, het eerste filter was gemaakt, en hij werkte ook.
<img width="919" alt="Screenshot 2024-01-19 at 12 57 01" src="https://github.com/Mennovlaming/insectenfilter/assets/24406793/db11bc5f-ecd0-4bef-9116-3752069c5be7">


We hebben besloten om onze Javascript, die behoorlijk groot begon te worden, op te delen in modules, om de code overzichtelijker te houden. Hierdoor moesten we wel gaan werken met imports en exports van functies, waar niet iedereen bekend mee was.

```Javascript
// imports, css en andere modules
import './style.css';
import * as filter from '/modules/filterModule.js';
import * as addFilterModule from '/modules/addFilterModule.js';
```

Dit is hoe onze filterfunctie werkt: 

```Javascript
const uniqueLandschapTypes = [...new Set(dataset.map(entry => entry.type))];

        const landschapDropdown = document.getElementById("landschapDropdown");
        landschapDropdown.innerHTML = "<option value=''>Selecteer</option>";
        uniqueLandschapTypes.forEach(landschap => {
          landschapDropdown.innerHTML += `<option value='${landschap}'>${landschap}</option>`;
        });
```
Eerst moet er gezorgd worden we alle unieke onderdelen uit de data halen, zodat we deze door kunnen geven aan de dropdowns, anders zou je elke keer dat een camera een foto maakt de locatie ervan in de dropdown krijgen, veel te veel. Door dit uniek te maken krijg je 1 keer per locatie (in dit geval landschap) in de dropdowns.

Daarna maken we een variabele waar we de id landschapdropdown in zetten, wat de dropdown in HTML bevat.
Vervolgens loopen we met een forEach loop door de unieke landschapstypes en maken we elke keer dat hij een unieke waarde tegenkomt een stukje HTML aan, in dit geval een optie in een select element!

### Charts

We willen de data die we filteren laten zien in een Linechart. op deze manier kan je goed zien waar er een piek ontstaat.
Voor de charts gaan we D3.js gebruiken, een javascript library waarmee je 'gemakkelijk' een data visualisatie kan maken.

Deze moet je eerst importeren zodat je gebruik kan maken van de library:
```Javascript
import * as d3 from 'd3';
```

Vervolgens maken we een line chart met de data die we uit de andere module halen (filterModule.js)
```Javascript
export function createLineChart(data) {
  // kijk of er data is
  if (!data || !Array.isArray(data) || data.length === 0) {
    console.error("Invalid data");
    return;
  }

  // standaard waardes voor hoogte breedte en margin
  const margin = { top: 20, right: 20, bottom: 30, left: 50 };
  const width = 700 - margin.left - margin.right;
  const height = 400 - margin.top - margin.bottom;

  // je wilt de huidige svg verwijderen en vullen met eigen data/up te daten met gefilterde data
  d3.select("#filteredData").selectAll("svg").remove();

  // ga naar de id filteredData, voeg daar de svg aan toe
  const svg = d3
    .select("#filteredData")
    .append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
    .append("g")
    .attr("transform", "translate(" + margin.left + "," + margin.top + ")");

  try {
    if (data && data.length > 0) {
      // ALs de data meer dan 0 is, wil je de volgende code uitvoeren, zo nee ga je naar else
      const x = d3.scaleLinear().domain([1, 12]).range([0, width]);
      const y = d3.scaleLinear().domain([0, 30]).range([height, 0]);

      // lijnfunctie
      const line = d3
        .line()
        .x(d => x(d.month))
        .y(d => y(d.count));

      // path van de lijn
      const linePath = svg.append("path")
        .data([data])
        .attr("class", "line")
        .style("stroke", "#6082B6")
        .style("stroke-width", 3) //Lijndikte
        .attr("d", line);

      // nodig om te animeren
      const totalLength = linePath.node().getTotalLength();
      // je haalt hier eerste de line weg, om hem even later weer terug te halen met een ease en duration van 1sec.
      linePath.attr("stroke-dasharray", totalLength + " " + totalLength)
        .attr("stroke-dashoffset", totalLength)
        .transition() 
        .duration(1000)
        .ease(d3.easeLinear)
        .attr("stroke-dashoffset", 0);

        // je animeert ook de circels zodat deze met de lijn mee gaan.
        const circles = svg.selectAll("circle")
        .data(data)
        .enter()
        .append("circle")
        .attr("cx", d => x(d.month))
        .attr("cy", d => y(d.count))
        .attr("r", 0) // begin met een range van 0 om ze te laten verschijnen
        .attr("fill", "black"); 
      
      // voeg animatie toe aan de cirkels
      circles.transition()
        .delay((d, i) => i * 100) // vertraag elke cirkel op basis van de index
        .duration(200) // duur van de animatie 0.2s
        .attr("r", 5); //we willen ze van 0 range naar 5 krijgen.

      // x-as toevoegen
      svg
        .append("g")
        .attr("transform", "translate(0," + height + ")")
        // 12 ticks
        .call(d3.axisBottom(x).ticks(12).tickFormat(d3.format("d")));

      // y-as toevoegen
      svg
        .append("g")
        .call(d3.axisLeft(y).ticks(15));
    } else {
      // als er geen data set is wil je dit loggen en een message geven.
      console.error("DataSets are undefined or empty");
      svg.append("text")
        .attr("x", width / 2)
        .attr("y", height / 2)
        .attr("text-anchor", "middle")
        .text("No data available");
    }
  } catch (error) {
    console.error("Error in createLineChart:", error);
  }
}

```
<img width="1187" alt="Screenshot 2024-01-24 at 10 24 50" src="https://github.com/Mennovlaming/insectenfilter/assets/24406793/134cd0df-7621-4546-ab0b-22b06897e2e9">

