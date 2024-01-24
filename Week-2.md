# Week 2

in week 2 hebben we wat meer informatie gekregen van de opdrachtgever, Chantal. Zij heeft ons een dataset gegeven waarmee we aan de slag zouden kunnen gaan, uit deze dataset zouden wij data moeten halen waarmee wij ons dashboard (eerste idee) zouden gaan vullen met data.


## Dataset omvormen naar JSON data
De dataset was enorm, met meer dan 300.000 regels in Excel was het een behoorlijke klus om dit bruikbaar te krijgen (ook gezien mijn laptop hem niet aankon). Uiteindelijk (in week 3/4) hebben we besloten om een subset te gebruiken van de hele dataset, omdat we hiermee wel konden werken. Een object van deze subset ziet er zo uit:


```JSON
{
      "id": 3,
      "location": "Lelystad-Boer-Kok",
      "region": "Flevoland",
      "type": "Agrarisch",
      "latitude": 52.4718,
      "longitude": 5.5103,
      "date": "27-7-2021",
      "month": "07",
      "time": "00:00:00",
      "datetime": "2021-07-27-00:00:00",
      "order": "Chironomidae",
      "family": "Dansmuggen",
      "confidence": 0.9960399504863856,
      "value1": 15509737884711000.0,
      "value2": 4058924564545320,
      "image": "20210727000000.jpg"
    },
```
Voor nu hebben we 'location' aangepast, 'month' toegevoegd zodat we deze niet uit de date hoefden te halen.
Hiermee konden we beginnen met het ontwikkelen van de eerste filters.