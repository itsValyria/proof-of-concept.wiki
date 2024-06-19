# 📅 03-06-2024 | Sprint Planning

## 1️⃣ Week 1

### Taken
* Proof of Concept
* We <3 Web Blog

### Checkpoints
* 2.4.1 op woensdag 05-06-2024
* 2.4.2 op vrijdag 07-06-2024

### Other
* Checkpoint We <3 Web?

## 2️⃣ Week 2

### Taken
* Proof of Concept
* We <3 Web Blog

### Checkpoints
* 2.4.3 op vrijdag 14-06-2024

### Other
* Checkpoint We <3 Web?

## 3️⃣ Week 3

### Taken
* Proof of Concept

### Checkpoints
* 2.1.1 op vrijdag 21-06-2024
* 2.1.2 op vrijdag 21-06-2024
* 2.1.3 op vrijdag 21-06-2024

### Other
* Inleveren Portflow op op vrijdag 21-06-2024, na alle feedback.

# 📅 03-06-2024 | In kaart brengen ontwikkeling

Vandaag hebben we als workshop onze ontwikkeling in kaart gebracht, hierbij hebben wij een bord gemaakt vol met post-its met alle methoden en technieken die wij hebben gebruikt, opgedeeld per fase van de development lifecycle. Ook hebben we de indicatoren bij de POST-its geschreven.

![IMG_6513](https://github.com/itsValyria/proof-of-concept/assets/76444716/cae97d59-8f92-4afd-b3b1-ace29975ed13)

### Alle indicatoren

**2.1.1** Ik heb hier goede feedback op, dus hoef niet per se iets nieuws. <br>
**2.1.2** Betere bewijslast mag, maar dat komt deze sprint. <br>
**2.1.3** Betere bewijslast mag, maar dat komt deze sprint.

**2.2.1** Goede bewijslast, niks meer aan doen. <br>
**2.2.2** Goede bewijslast, niks meer aan doen. <br>
**2.2.3** 🚨 Nog geen bewijslast, iets aan doen! 🚨

**2.3.1** Redelijk goeie feedback, hoeft niet per se iets bij. <br>
**2.3.2** Goede bewijslast, niks meer aan doen. <br>
**2.3.3** Goede bewijslast, niks meer aan doen. 

**2.4.1** Redelijk goeie feedback, hoeft niet per se iets bij. <br>
**2.4.2** Redelijk goeie feedback, hoeft niet per se iets bij. <br>
**2.4.3** Goede bewijslast, niks meer aan doen.

**2.5.1** 🚨 Nog geen bewijslast, iets aan doen! 🚨 <br>
**2.5.2** 🚨 Framework Blog inleveren, Koop? 🚨 <br>
**2.5.3** Goede bewijslast, niks meer aan doen.

# 📅 03-06-2024 | Briefing

We hebben vandaag met zijn alle de briefing voorbereid, en alle vragen bedacht die wij willen stellen. We hebben een [gedeelde google doc](https://docs.google.com/document/d/1A92La-tQCQ816x9RYQvH84mRu90qohHGD8jFd203jWA/edit#heading=h.csld6bc2uu47) en een Discord server gemaakt om met elkaar te communiceren.

Om 14:00 waren we met zijn vieren bij Fabrique aangekomen, en hebben wij onze meeting gehad. Ze hebben ons een korte presentatie gegeven over Fabrique, wie zij zijn, en wat onze opdracht is. Ze waren ervan bewust dat de opdracht wellicht wat moeilijk is, maar dat maakt wel dat dit een leuke uitdaging is voor ons.

20 juni presenteren wij ons project, en in de tussentijd hebben wij donderdag 6 juni en donderdag 13 juni een google meet waar we de voortgang kunnen bespreken.

# 📅 03-06-2024 | Debriefing

Vandaag hebben wij de debriefing gemaakt en opgestuurd! 

![image](https://github.com/itsValyria/proof-of-concept/assets/76444716/5c75ee44-37d5-41d5-8486-7241c654f8e9)

# 📅 03-06-2024 | Opzetten project

Ik ben begonnen met het opzetten van het project, ik heb een public en views folder aangemaakt en een boilerplate voor de server gemaakt met een route voor de index! Daarna heb ik gezorgd dat ik de data kan fetchen en dat het ook echt allemaal werkt.

### Resultaat

```js
// Importeer het npm pakket express uit de node_modules map
import express from "express";

// Importeer de zelfgemaakte functie fetchJson uit de ./helpers map
import fetchJson from "./helpers/fetch-json.js";

// Declare de base URL van de directus API
const baseUrl = "https://fdnd-agency.directus.app";

// Maak een nieuwe express app aan
const app = express();
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Stel ejs in als template engine
app.set("view engine", "ejs");

// Stel de map met ejs templates in
app.set("views", "./views");

// Gebruik de map 'public' voor statische resources, zoals stylesheets, afbeeldingen en client-side JavaScript
app.use(express.static("public"));

// Fetch de data van de API
const fetchFromApi = (endpoint) => {
  return fetchJson(baseUrl + '/' + endpoint)
    .then((response) => {
      return response.data;
    })
    .catch((error) => {
      console.error('Error fetching from API:', error);
      throw error;
    });
};

// Fetch de data van de API van Fabrique Art Objects
const fetchData = () => {
  return fetchFromApi("items/fabrique_art_objects");
};

// Maak een index route die de data van fabrique_art_objects haalt
app.get("/", (request, response) => {
  fetchData()
    .then((data) => {
      response.render("index", { artObjects: data });
    })
    .catch((error) => {
      console.error("Error fetching data:", error);
      response.status(500).send("Error fetching data");
    });
});

// Poort instellen waarop Express moet luisteren
app.set("port", process.env.PORT || 8000);

// Start de Express server
app.listen(app.get("port"), function () {
  console.log(`Applicatie gestart op http://localhost:${app.get("port")}`);
});
```

# 📅 03-06-2024 | Hard coded responsive header

Tot slot heb ik vandaag de header gecode, ik wist namelijk nog mijn god niet hoe ik moest beginnen aan die canvas, maar wilde wel even coden. Ik heb bijna een exacte, responsive, replica gemaakt van het aangeleverde menu. Daar ben ik heel blij mee. Ik had alleen wat problemen met de Arabische tekst, die viel bij mij namelijk wat breder uit, maar ik wist niet zo goed hoe ik dat op moest lossen. Ik denk dat dat een kwestie van font is. Het ziet er zeker niet slecht uit nu though!

### Resultaat

![image](https://github.com/itsValyria/proof-of-concept/assets/76444716/d5d9b0cb-8515-4501-bbb9-e5db2bffa949)


# 📅 04-06-2024 | Breakdown schets canvas

Ik heb vandaag een lichtelijke breakdown schets gemaakt, er staat nog niet echt code bij, dit omdat ik eerst mijn doceten om advies wil vragen. Ik vind deze opdracht best wel moeilijk.

![image](https://github.com/itsValyria/proof-of-concept/assets/76444716/c57dc00b-3500-4200-8323-15a45b3f6a5f)

# 📅 04-06-2024 | Invoeren Data API

Van Joost hebben we de mock data gekregen en de foto's die hierbij horen, ik heb zo'n 20 regels ingevoerd voor dummys.

![image](https://github.com/itsValyria/proof-of-concept/assets/76444716/266cadef-04ae-4bb6-95e8-fffc7f94671e)

# 📅 11-06-2024 | Paginatie functie (server-side)

Om toch iets met PE te doen voor deze opdracht heb ik een server-side paginatie functie ingebouwd, en er daarbij ook voor gezorgd dat als alle resultaten op zijn, hij opnieuw alle resultaten laat zien, in een oneindige loop dus. Door dit met paginatie te doen lukt dit nog enigszins. Ook heb ik hover states toegevoegd aan het pagination menu. Ook heb ik het image grid een vaste height gegeven, zodat het pagination menu niet  shift bij het inladen van de website.

Ik wil graag nog iets doen met het inladen van de foto's, omdat dit nu vrij lang duurt. Ik ga hiervoor hulp vragen aan Krijn.

<img width="334" alt="image" src="https://github.com/itsValyria/proof-of-concept/assets/76444716/ee32b287-ab61-4bc8-a523-1db78f1d4806">

# 📅 12-06-2024 | Zero/Error/Empty state schets

Ik heb een Error/Empty state schets gemaakt. Eigenlijk is een empty state niet nodig, want het zou nooit moeten kunnen dat er geen resultaten zijn behalve door een technische fout. Daarom heb ik er in mijn design bewust voor gekozen om er eigenlijk alleen een 'error' van te maken met een try again knop. Hier heb ik dan zowel Engels als Arabisch in staan, zodat het overeenkomt met de rest van de website (de header.)

![Untitled_Artwork](https://github.com/itsValyria/proof-of-concept/assets/76444716/2614b616-117a-4251-bc25-5b97b1e937aa)

# 📅 12-06-2024 | Dummy Search Bar

Ook heb ik een dummy search bar toegevoegd, deze hoeft niet te werken maar zat wel in het ontwerp. Voor duidelijkheid en cleanliness heb ik geprobeerd deze toe te voegen naast de paginatie, zodat je eigenlijk één duidelijke bar hebt. Op mobiel heb ik vanwege de kleine ruimte er wel voor gekozen het onder elkaar te doen. Dit is het eindresultaat:

![image](https://github.com/itsValyria/proof-of-concept/assets/76444716/a9238fdb-b825-4b3f-a59a-ef4872562100)

# 📅 13-06-2024 | Zero/Error/Empty state build

Ik heb de zero/error state gebouwd, het is er zo uit komen te zien:

![image](https://github.com/itsValyria/proof-of-concept/assets/76444716/fd2ac3f7-25ab-48f2-9aad-a10f9a34b3ce)

# 📅 14-06-2024 | Nieuwe branch nieuwe build: V2

Omdat ik niet tevreden was met het design wat ik tot nu toe had heb ik besloten een nieuwe branch aan te maken en voor het grootste deel opnieuw te beginnen. Dit bleek een hele goede keus, want mijn pagina lijkt nu veel meer op het aangeleverde design en de code is een stuk schoner. De volgende stap? Server-side knop met 'load more' en infinite scrolling enhancement met client-side JS. Ik wil ook nog graag het grid zo maken dat het 'infinite' lijkt door cut-out effects.

Zo ziet het er nu uit:

![PHOTO-2024-06-14-18-53-20](https://github.com/itsValyria/proof-of-concept/assets/76444716/320363de-6685-41e2-bb3a-4d18d8b6f4d0)

# 📅 16-06-2024 | Server-side load more

Ik heb een 'load more' knop toegevoegd aan de pagina, zodat als JavaScript uitgeschakeld is in de browser, je alsnog meer content kunt laden. Ik heb geprobeerd het zo te maken dat je na de refresh gelijk weer naar beneden scrollt door middel van een id en een anchor, maar dit werkte niet. Verder werkt het wel :) De resultaten worden herhaalt.

```ejs
    <form class="load__more" method="GET" action="/">
      <input type="hidden" name="repeat" value="<%= repeatCount + 1 %>">
      <button id="loadmore" type="submit">Load More</button>
    </form>
```

```js
// Index route voor de hoofdpagina
app.get("/", (request, response) => {
  const repeatCount = parseInt(request.query.repeat, 10) || 1;

  // Haal alle data op, herhaal deze met het opgegeven aantal
  fetchAllData()
    .then((data) => {
      const repeatedData = [];
      for (let i = 0; i < repeatCount; i++) {
        repeatedData.push(...data);
      }
      response.render("index", { artObjects: repeatedData, repeatCount });
    })
    .catch((error) => {
      console.error("Fout bij ophalen van data:", error);
      response.status(500).send("Fout bij ophalen van data");
    });
});
```

# 📅 17-06-2024 | Client-side infinite scroll

Als client-side scripting enhancement heb ik een functie gemaakt waarbij de repeatcount uitvoert als je aan de onderkant van de pagina bent. Op deze manier heb je dus een infinite scroll. Als je bijna onderaan de pagina bent (lees: 100px erboven) dan zorgt deze code ervoor dat de fetchData functie uitgevoerd wordt:

```js
 const observer = new IntersectionObserver(entries => {
    if (entries[0].isIntersecting && !isLoading) {
      page += 1;
      fetchData(page);
    }
  }, {
    root: null,
    rootMargin: '0px 0px 100px 0px',
    threshold: 0.1
  });

  observer.observe(sentinel);

  fetchData(page)
    .catch(error => {
      console.error('Fout bij initiële data ophaling:', error);
    });
```

# 📅 19-06-2024 | Mergen branch V2 naar main

Ik ben klaar met de grootste veranderingen aan V2, en daarom heb ik het door middel van een pull request gemerged naar main. Er waren wat merge conflicts, deze heb ik opgelost met de hand en daarna heb ik gemerged. Yay.

![image](https://github.com/itsValyria/proof-of-concept/assets/76444716/95c99599-e0fc-4b14-980f-2b64d00e3112)

# 📅 19-06-2024 | Live zetten website

Ik heb de website een live link gegeven door middel van render.com. Bekijk het eindresultaat [hier](https://proof-of-concept-dmzk.onrender.com/)!

<img width="1197" alt="image" src="https://github.com/itsValyria/proof-of-concept/assets/76444716/0b841c24-5aa5-4978-aed7-3e16b8d64f2e">

# 📅 20-06-2024 | Testen

### Tab test

Tabben op de website gaat goed, elk ding waar ik wil dat je op kunt tabben gebeurt ook, echter omdat ik gebruik maak van een masonry grid, gaat de tab op de fotos wel naar verticaal ipv horizontaal. Ik weet niet echt of dit wenselijk is, maar op dit moment kan ik het niet veranderen. Het werkt tenminste wel :P

### Screenreader test

Met een screenreader ging de test SUPER! Ik ben heel tevreden. Bij het hoveren over het art piece hoorde je de alt van de image, dus zolang dit de naam is kan iedereen horen welk art piece er staat. Ook bij het tabben hoor je de juiste alt.

### HTML Validator

Uit de HTML validator kwam dat ik een aantal sections heb die geen header hebben, dit klopt, deze heb ik veranderd naar divs. De meeste docenten weten het al, maar sinds begin van dit jaar heb ik een angst voor divjes.... dus gebruik ik nogal veel sections. Oeps. I'm learning okay... :P 

<img width="1542" alt="Screenshot 2024-06-19 at 10 08 50" src="https://github.com/itsValyria/proof-of-concept/assets/76444716/72534e17-b837-43b1-a12f-6af9db462249">

# 📅 20-06-2024 | Sprint Review

Donderdag zijn wij weer met zijn allen bij Fabrique geweest. ...