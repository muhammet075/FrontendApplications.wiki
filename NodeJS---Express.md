Voor dit vak heb ik een NodeJS server opgezet en als framework heb ik Express gebruikt. NodeJS is een open source en multiplatform JavaScript-runtime-omgeving waarmee JavaScript buiten een browser om uitgevoerd kan worden. Express is een framework wat in NodeJS gebruikt kan worden. Express is een minimaal en flexibel NodeJS webapplicatieframework dat een krachtig set aan functies biedt voor web en mobiele applicaties.
<br/>

Node.js is de afgelopen jaren snel gegroeid. Dit is te danken aan de uitgebreide lijst met functies die het biedt:
<br/><br/>
Makkelijk – Het is vrij eenvoudig om met Node.js te beginnen. Het is een goede keuze voor beginners op het gebied van webontwikkeling. Met veel tutorials en een grote community is het heel eenvoudig om aan de slag te gaan.<br/><br/>
Schaalbaar – Het biedt enorme schaalbaarheid voor applicaties. Omdat Node.js single-threaded is, kan het een groot aantal gelijktijdige verbindingen verwerken met hoge doorvoer.<br/><br/>
Snelheid – Niet-blokkerende thread-uitvoering maakt Node.js nog sneller en efficiënter.<br/><br/>
Pakketten – Er is een groot aantal open source Node.js packages beschikbaar die je werk kunnen vereenvoudigen. Er zijn momenteel meer dan een miljoen pakketten in het NPM ecosysteem.<br/><br/>
Sterke back-end – Node.js is geschreven in C en C++, wat het snel maakt en functies toevoegt als netwerkondersteuning.<br/><br/>
Multi-platform – Doordat het meerdere platforms ondersteunt kan je eenvoudig SaaS websites, desktop apps en zelfs mobiele apps maken, allemaal met Node.js.<br/><br/>
Makkelijk te onderhouden – Node.js is een makkelijke keuze voor developers, aangezien zowel de front-end als de back-end met een taal kunnen worden beheerd, JavaScript.<br/><br/>
bron: https://kinsta.com/nl/kennisbank/wat-is-node-js/


Met de onderstaande code wordt Express aangeroepen en gebruikt voor in de NodeJS Server. Ook wordt er een port aangemaakt.
```
const express = require("express");
const expressLayouts = require("express-ejs-layouts");
const app = express();
const port = process.env.PORT || 5000;
```

Hier wordt er statische bestanden beschikbaar gesteld, bijvoorbeeld javascript en css bestanden.
```
app.use(express.static("public"));
app.use("/css", express.static(__dirname + "public.css"));
app.use("/js", express.static(__dirname + "public.js"));
```

Hier wordt er een route aangemaakt, bijvoorbeeld als er na de url of de slash ( / ), niks wordt getypt, dan rendert de server de index.ejs pagina. Voor elke pagina heb ik een specifiek route aangemaakt.
```
app.get("/", (req, res) => {
  res.render("index");
});
```

## EJS
EJS is een templating taal wat gebruikt wordt in Exrpess. Bijvoorbeeld je maakt een component body aan, en die plaats je dan in de index bestand. Dat bestand is altijd open op de browser en die wordt de heletijd gerefesht met nieuwe content, bijvoorbeeld als je op een andere link binnen de site klikt, blijft de index pagina nog steeds open maar alles in de `<%- body %>` tag veranderd alleen.

```
<header>
</header>
      <main><%- body %></main>
<footer>
</footer>
```
<br/>

## API Fetchen
Hieronder wordt met async en await een api gefetcht. Op de pagina <a href="https://github.com/muhammet075/FrontendApplications/wiki/Inwoners-Nederland">Inwoners Nederland</a> ben ik er dieper op ingegaan.
```
async function handleSteden(req, res) {
  const stedenApi = await fetch(
    "https://countriesnow.space/api/v0.1/countries/"
  )
    .then((res) => res.json())
    .then((json) => {
      let stedenData = json.data[150].cities;

      console.log(stedenData);

      let stedenArray = [];

      for (let i = 0; i < stedenData.length; i++) {
        stedenArray.push(stedenData[i]);
      }

      console.log(stedenArray);

      res.render("plaatsen", {
        stedenArray: stedenArray,
      });
    });
}
```
<br/>

De app is gedployed op heroku 🚀🚀<br/>
https://frontendapplications.herokuapp.com/