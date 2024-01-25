# live zetten

Tijdens het live zetten liepen we tegen een probleem aan. Vercel (waarmee we het live wouden zetten), pakte onze data.json niet, om deze reden werd er totaal geen content geladen, geen grafieken, geen dropdowns, met andere woorden, niks werkte. 

Om toch voor nu een toonbare live variant te hebben hebben we de data hardcoded in de filterModule gezet, hiervoor was de fetch niet meer nodig, de code is als volgt omgebouwd: 

```Javascript
const hardcodedData = [
        {
          "id": 1,
          "location": "Lelystad-Boer-Kok",
          "region": "Flevoland",
          "type": "Agrarisch",
          "latitude": 52.4718,
          "longitude": 5.5103,
          "date": "27-7-2021",
          "month": "07",
          "time": "00:00:00",
          "datetime": "2021-07-27-00:00:00",
          "order": "Limoniidae",
          "family": "Steltmuggen",
          "confidence": 0.6390138814846674,
          "image": "20210727000000.jpg"
        }, 
//Rest van de data

dataset = hardcodedData;

```