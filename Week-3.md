# Week 3

De eerste opzet van het project was duidelijk, we zouden een soort landkaart krijgen met klik opties, als je op een provincie zou klikken zou je insectenpopulatie data zien van de bijhorende provincie. 

![image](https://github.com/Mennovlaming/insectenfilter/assets/24406793/9fdb8ccc-e4c2-4f5c-b5d2-85d1d37181fb)
De vierkanten met de provincienamen zouden later samen een landkaart van Nederland gaan vormen.

Na een fetch van het lokale bestand genereren we HTML met Javascript om informatie te tonen: 


```Javascript
function generateDetailsSection(item) {
    return `
    <ul class="details-section">
        <li><strong>ID:</strong> ${item.id}<br>
        <li><strong>Location:</strong> ${item.location}<br>
        <li><strong>Region:</strong> ${item.region}<br>
        <li><strong>Latitude:</strong> ${item.latitude}<br>
        <li><strong>Longitude:</strong> ${item.longitude}<br>
        <li><strong>Date:</strong> ${item.date}<br>
        <li><strong>Time:</strong> ${item.time}<br>
        <li><strong>Datetime:</strong> ${item.datetime}<br>
        <li><strong>Order:</strong> ${item.order}<br>
        <li><strong>Family:</strong> ${item.family}<br>
        <li><strong>Image:</strong> ${item.image}<br>
    </ul>`;
}

document.addEventListener('DOMContentLoaded', async function () {
    const data2021 = await fetchData('data21.json');
    const data2022 = await fetchData('data22.json');

    const provinceList = document.getElementById('provinceList');
    const detailsSection = document.querySelector(".details-section");

    provinceList.addEventListener('click', function (event) {
        if (event.target.tagName === 'LI') {
            const provinceName = event.target.textContent.trim();
            const provinceData2021 = data2021.filter(item => item.region === provinceName);
            const provinceData2022 = data2022.filter(item => item.region === provinceName);

            if (provinceData2021.length > 0 || provinceData2022.length > 0) {
                console.log(`Selected Province Data for ${provinceName} in 2021:`, provinceData2021);
                console.log(`Selected Province Data for ${provinceName} in 2022:`, provinceData2022);

                detailsSection.innerHTML = '';
                if (provinceData2021.length > 0) {
                    detailsSection.innerHTML += `<h2>Data for ${provinceName} in 2021</h2>`;
                    detailsSection.innerHTML += provinceData2021.map(item => generateDetailsSection(item)).join('');
                    createLineChart(provinceData2021, provinceData2022);
                }

                if (provinceData2022.length > 0) {
                    detailsSection.innerHTML += `<h2>Data for ${provinceName} in 2022</h2>`;
                    detailsSection.innerHTML += provinceData2022.map(item => generateDetailsSection(item)).join('');
                    createLineChart(provinceData2021, provinceData2022);
                }

            } else {
                console.error('Data not found for Province:', provinceName);
                detailsSection.innerHTML = 'Data not found.';
            }
        }
    });
});

```