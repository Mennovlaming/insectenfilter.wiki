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
