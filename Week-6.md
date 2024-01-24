# Week 6

Dit is de laatste week van het project, er moest nog een hoop afgemaakt worden en het zou de laatste week niet zijn als alles niet stuk ging. 
![Screenshot 2024-01-24 at 10 24 36](https://github.com/Mennovlaming/insectenfilter/assets/24406793/33bcecf2-d8fb-44ff-a5b2-4bad1546447c)
We kregen deze Errors in de console, en na 2 dagen van loggen en alles uitproberen hebben we ervoor gekozen om deze functionaliteit helaas maar te laten schieten, dit was de functionaliteit om meerdere lijnen in de chart te krijgen van meerdere verschillende filtersets.

Om dit een klein beetje te compenseren, hebben we ervoor gekozen om extra bar charts toe te voegen met informatie van de insectensoort van de bijpassende provincie/plaats/landschap. 

Dit was uiteindelijk toch nog dichter bij de opdracht dan de andere functies, en na een paar lange avonden, is het gelukkig gelukt om een werkend filter te hebben.

<img width="1275" alt="image" src="https://github.com/Mennovlaming/insectenfilter/assets/24406793/04c7a9f6-f40b-4da7-ae0a-d62cc5f149de">

```Javascript
export function createBarChart(familyCounts) {
  // roep de div aan
  const barChartContainer = d3.select('#barChart');

  // leeg deze net als de linechart
  barChartContainer.html('');

  // Basis waardes
  const width = 300;
  const chartHeight = 400;
  const margin = { top: 20, right: 20, bottom: 30, left: 50 };
  const height = chartHeight - margin.top - margin.bottom;

  // Sorteer van hoog naar laag
  familyCounts.sort((a, b) => b.count - a.count);

  // bepaal de scale voor de x-as
  const xScale = d3.scaleLinear()
    .domain([0, 15])  // nummers op de x-as
    .range([0, width]);

  // vaste hoogte voor de bars
  const barHeight = 27;
  const barSpacing = 2; //Vaste spacing tussen de bars

  // bereken de totale hoogte die de bars zullen innemen
  const totalBarHeight = (barHeight + barSpacing) * familyCounts.length;

  // bepaal de scale voor de y-as
  const yScale = d3.scaleBand()
    .domain(familyCounts.map(d => d.family))
    .range([0, totalBarHeight]) //Gebruik de totale hoogte
    .paddingInner(barSpacing / totalBarHeight) // Vaste ruimte tussen de bars
    .paddingOuter(barSpacing / totalBarHeight);

  // Voeg een SVG toe aan de div
  const svg = barChartContainer.append('svg')
    .attr('width', width + margin.left + margin.right)
    .attr('height', chartHeight)
    .append('g')
    .attr('transform', 'translate(' + margin.left + ',' + margin.top + ')');

  // Voeg de bars toe aan de diagram
  svg.selectAll('rect')
    .data(familyCounts)
    .enter().append('rect')
    .attr('x', 0)
    .attr('y', d => yScale(d.family))
    .attr('width', 0)
    .attr('height', barHeight)
    .attr('fill', '#6082B6')
    .transition()// kleine animatie van 1s
    .duration(1000)
    .attr('width', d => xScale(d.count));

    svg.selectAll('text')
    .data(familyCounts)
    .enter().append('text')
    .text(d => d.family) // tekst is de naam van de soort
    .attr('x', 5)// 5px van de x-as
    .attr('y', d => yScale(d.family) + barHeight / 2) // Plaats de tekst in het midden van de bar
    .style('fill', 'black') 
    .style('font-size', '12px')
    .style('alignment-baseline', 'middle');// center

  // x-as toe
  svg.append('g')
    .attr('transform', `translate(0, ${height})`)
    .call(d3.axisBottom(xScale).ticks(8));

  // y-as toe
  svg.append('g')
    .call(d3.axisLeft(yScale))
    .selectAll('text')
    .remove()// voorkom dubbele text
    .style('text-anchor', 'end');
}

```