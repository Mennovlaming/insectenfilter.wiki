# Week 4

Week 4 was de eerste week na de kerstvakantie en we waren na een feedbacksessie en nieuwe informatie van Chantal een andere weg ingeslagen. Hier kwamen we ook tot de conclusie dat werken met de hele dataset geen optie was. We hebben nu definitief een subset/dummydata gebruikt.

Dit is ook het punt waar we hebben besloten niet de hele applicatie live te ontwikkelen. We hebben besloten om een Figma prototype op te leveren en een filter van de data te ontwikkelen, zodat er in ieder geval een sterke richting zou zijn om op te gaan.

Nu dit besloten was, konden we voor nu ook de landkaart laten voor wat het was. 
Helemaal opnieuw begonnen hadden we dit als eerste scherm. 

<img width="1220" alt="Screenshot 2024-01-19 at 10 18 51" src="https://github.com/Mennovlaming/insectenfilter/assets/24406793/57f6a260-39ea-462c-9679-cd951100e477">

```Javascript
function initFilter() {
    fetch('/data/data21.json')
      .then(response => response.json())
      .then(data => {
        dataset = data;
        console.log('Data fetched:', dataset);
      })
      .catch(error => {
        console.error('Error fetching data:', error);
      });
}
```

Op deze manier hebben we data gefetchd om het vervolgens door te gebruiken in andere functies.