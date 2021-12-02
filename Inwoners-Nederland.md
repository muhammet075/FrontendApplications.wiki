# Inwoners Nederland

## API

Met een opgezette NodeJS Server heb ik een API `gefetcht`. De API (https://countriesnow.space/api/v0.1/countries/population), gaat over landen en dan per land informatie. Ik heb data over Nederland uit de API gehaald, Nederland was nummer 186 in de lijst dus heb ik met `[185]` Nederland kunnen definiëren. Ik heb de inwoners aantal van de afgelopen jaren van Nederland opgehaald en ik heb heb de miljoen getallen afgerond.<br/>

## Data

Eerst haal ik de data op met een loop en vervolgens rond ik de getallen af, met de `.slice` commando. Daarmee haal ik 4 karakters aan het eind weg. Dus bijvoorbeeld 17000000 wordt dan 170.

`var afronden = nieuwData[i].value.toString().slice(0, -4);`
<br/>

Na het afronden heb ik een komma geplaatst na de eerste karakter. Dus 17000 wordt dan 1.70

`var decimalen = afronden.slice(0, 2) + "." + afronden.slice(2);`
<br/>

Na het afronden en het decimalen van de data heb ik het in een nieuwe array gepusht en vervolgens laten renderen naar de EJS bestand. In mijn script heb ik met EJS de nieuwe array gevuld met data die ik heb afgerond.<br/>

Met EJS wordt de data uit de API toegevoegd in de array
```
     const dataNederland = [
          <%for (i = 20; i < inwoners.length; i++) {%>
            { inwoners: <%= inwoners[i] %>, jaar: <%= nieuwData[i].year %> },
          <%}%><br/>
        ];
```
<br/>

## D3
Met EJS heb ik met een loop de inwoners van Nederland van 1960 tot en met 2018 in een lijst weergegeven. De data is afkomstig uit de server.js bestand. Vervolgens ben ik aan de slag gegaan met D3.

Ik heb met de Data een barchart gemaakt, op de X-as staat de inwoners aantal en op de Y-as de jaren die de inwoners vertegenwoordigen. 


De groottes van de margin width en height definieren voor de grafiek. Met deze variabelen heb ik in de code gebruikt voor de grafiek
```
    const margin = { top: 80, bottom: 0, left: 150, right: 0 };
    const width = 1000 - (margin.left - margin.right);
    const height = 1000 - (margin.top - margin.bottom);
```
Vervolgens maak ik de SVG aan, ik selecteer de ID waar de grafiek moet komen, en voeg er "svg" toe. Daarna wordt de data met de inwoners met de tag `.data.` toegevoegd en met d3.descending wordt het van groot naar klein gedisplayd.
```
    const svg = d3
      .select("#grafiekNL")
      .append("svg")
      .data(dataNederland.sort((a, b) => d3.descending(a.inwoners, b.inwoners)))
      .attr("width", width + (margin.left + margin.right))
      .attr("height", height + (margin.top + margin.bottom));
```
<br/>


Voor de Y-as heb ik een domein toegevoegd van 13 tot en met 17. Met .paddingInner worden de groottes van de rechthoeken in de chart verkleind.
```
const yschaal = d3
      .scaleBand()
      .domain([16, 17])
      .paddingInner(0.3)
      .range([margin.bottom, height - margin.top]);
```

En voor de X-as wordt de lengte min de margin left en right gedaan. Dat de range is.
`const xschaal = d3.scaleLinear().range([width - margin.left, margin.right]);`



## Filteren
Ik heb ook een filter functie aangemaakt. Ik heb een checkbox aangemaakt met een label laatste 10 jaar weergeven. Als de label gecheckt wordt, wordt er een if state geactiveerd. Een nieuwe variabel wordt aangemaakt met de data die groter is dan 16.4. Hierdoor krijg je de resultaten te zien van de afgelopen 10 jaar.
```
    d3.select("#FilterJaren").on("change", function () {

      const checked = d3.select(this).property("checked");
      if (checked === true) {

        const gefilterd = dataNederland.filter((d) => d.inwoners > 16.4);

        return update(gefilterd);
      }
      update(dataNederland);
    });
```

<img src="https://camo.githubusercontent.com/de9f1f5a9dc42fa6fc2550d6ec3b5b595899149f5440218511d5ec07f79fb43c/68747470733a2f2f692e6962622e636f2f6754466b3764702f53636865726d61666265656c64696e672d323032312d31322d30322d6f6d2d31332d33332d35302e706e67" alt="Grafiek" width="400px"
/>