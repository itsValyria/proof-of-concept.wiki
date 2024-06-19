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