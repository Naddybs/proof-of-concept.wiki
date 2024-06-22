# Bouwfase BNR BUSINESS BEATS

## Code conventies & principes

### Principes
* `Toegankelijkheid:` Ervoor zorgen dat de code toegankelijk is voor mensen met verschillende niveaus van waardigheden en beperkingen, zorgen voor een inclusieve web omgeving.
* `Progressive enhancement:` Werken in lagen. Eerst de website bouwen met een core functionality die werkt zonder JS of CSS. Daarna geleidelijk verbeteringen toe voegen voor gebruikers met geavanceerdere browsers of devices.
* `Performance:` Website testen op performance en denken aan hoe snel je website en onderdelen daarvan worden geladen.
* Responsiveness: Ervoor zorgen dat de code zich aanpast aan verschillende schermformaten, voor een goede gebruikerservaring ongeacht het apparaat waar ze het op bekijken.
* `DRY methode:` DRY methode toevoegen om herhaling in de code te minimaliseren. Herbruikbare componenten gebruiken en code zo kort mogelijk houden.
* `Nesting & semantiek:` Behoudt code structuur door het gebruik van nesting en elementen gebruiken met semantische waarde.
### Conventies
* `Browsercompatibiliteit:` Zorg ervoor dat de website goed werkt in verschilende webbrowsers en op vercshilende devices door gebruik te maken van goede HTML CSS en JS. Hierbij de website testen op browserstack en mogelijke issues ontdekken en de website hierdoor verbeteren.
* `Clientside scripting:`
* `Code refactoring:`

***
### `Ik heb allereerst een server opgezet en gestart. Hiervoor heb ik een paar stappen ondernomen`;
* `Importeren van Express:`
Hier importeer je het npm pakket express, wat nodig is om een webserver te maken in Node.js.
* `Creëren van een Express app:`
Hier maak je een nieuwe Express applicatie aan, die fungeert als je server.
* `Instellen van de View Engine:`
Hier stel je in dat je server de ejs-template-engine moet gebruiken voor het renderen van dynamische HTML-pagina's.
* `Gebruik maken van Statische Bestanden:`
Hier geef je aan dat de server de 'public' map moet gebruiken voor het serveren van statische bestanden zoals CSS en afbeeldingen.
* `Het Parsen van Request Data:`
Dit stelt de server in om gemakkelijker te werken met request data, zoals gegevens die zijn verzonden via formulieren.
* `De poort instellen om je server op te starten`

***

### `Serverside rendering`
Serverside rendering houdt in dat HTML pagina's worden gegenereerd door de server en vervolgens naar de client worden verzonden. Hierdoor zijn er snellere laadtijden en betere SEO prestaties omdat zoekmachines de volledige HTML inhoud kunnen indexeren.

Toepassing in code:

```Server.js
// Dit is het startpunt van de applicatie. Hierin wordt de express server opgestart en worden de benodigde middleware en routes ingesteld.

import express from 'express';
const app = express();
const port = 3000;
import fetchJson from './helpers/fetch-json.js';

// Hiermee zet je de view engine van de express applicatie op ejs en zorg je ervoor dat de views in de map views worden opgeslagen.
// Daarnaast maak je de public map statisch zodat de bestanden in deze map kunnen worden opgehaald.
// Ook gebruik je de express.urlencoded middleware om het werken met request data makkelijker te maken.
app.set('view engine', 'ejs');
app.set('views', 'views');
app.use(express.static('public'));
app.use(express.urlencoded({ extended: true }));

// Hiermeer haal je de mp3 en articles data op van de BNR API. 
// Eerst defiieer je constante variabelen voor de mp3 en articles data.
// Vervolgens haal je de data op met de fetchJson functie die eerder is geimporteerd.
const mp3 = 'http://playerservices.streamtheworld.com/api/livestream-redirect/BNR_BUSINESS_BEATS.mp3';
const articles = await fetchJson('https://api.mobile.bnr.nl/v1/articles');

// Hiermee zorg je ervoor dat de index.ejs file wordt gerenderd wanneer de root van de server wordt aangeroepen.
// Je geeft de mp3 en articles data mee aan de index.ejs file.
// In de ejs tempate kun je deze data dan gebruiken om de mp3 en articles weer te geven.
app.get('/', (req, res) => {
    res.render('index', { mp3: mp3, 
        articles: articles });
});

 // Dit zorgt ervoor dat de server start op poort 3000 en dat er een bericht wordt gelogd in de console wanneer de server is gestart.
 app.set('port', process.env.PORT || 3000);
     app.listen(app.get('port'), function () {
        console.log(`Application started on http://localhost:${app.get('port')}`);
    });
```

***

### `Partials`
Partials zijn herbruikbare stukjes template code die in meerdere templates kunnen worden ingevoegd.

- De head sectie wordt gedefinieerd in een partial `(partials/head.ejs)`.
Deze partial wordt ingevoegd in de hoofdtemplate (index.ejs) met `<%- include('partials/head') %>`.

Toepassing in code:

`partials/head.ejs`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="/styles/styles.css">
    <script src="/scripts/interaction.js" defer></script>
    <script src="https://cdn.jsdelivr.net/npm/audiomotion-analyzer@latest/dist/audiomotion-analyzer.min.js"></script>
    <script src="https://kit.fontawesome.com/7797793209.js"></script>
</head>
<body>
    
    <body>
        <header>
                <nav>
                    <img src="../assets/BNR-Logo-Business-Beats-WHITE.png" alt="BNR Logo" id="logo">
                    <ul>
                        <li><a href="#">Home</a></li>
                        <li><a href="#">Nieuws</a></li>
                        <li><a href="#">Programma's</a></li>
                        <li><a href="#">Contact</a></li>
                    </ul>
                </nav>
        </header>
 ```
`index.ejs`

```html
<html lang="en">
<%- include('partials/head') %>
<body>
```

***

### `Dynamisch data weergeven`
In de index.ejs template wordt de dynamische data zoals de mp3 en artikelen weergegeven.
```html
 <audio id="audio" src="http://playerservices.streamtheworld.com/api/livestream-redirect/BNR_BUSINESS_BEATS.mp3?<%= Date.now() %>" controls preload="none"></audio>

<article class="articles">
    <h1>Laatste Artikelen</h1>
        <ul>
        <% articles.forEach(function(article, index) { %>
            <li class="article-card">
                 <img src="<%= article.photo.URL %>" alt="<%= article.title %>">
                 <h2><a href="<%= article.url %>"><%= article.title %></a></h2>
                     <div class="article-meta">
                        <p class="author"><%= article.author %></p>
                        <p class="date"><%= article.publishedAt %></p>
                     </div>
            </li>   
      <% }); %>
       </ul>
</article>
```

***

### `Css voor styling`

`Custom properties en responsiveness`

Voor de styling van heb ik gebruik gemaakt van CSS. Custom properties maken het eenvoudig om kleuren en lettertypen consistent toe te passen, en media queries zorgen ervoor dat de layout responsief is.

```css
@font-face {
    src: url(/BNR-Typography/PJS/PlusJakartaSans-Italic-VariableFont_wght.ttf) format('truetype');
    font-family: 'PJS';
}

:root {
    --primary-clr: #FFD200;
    --font: 'PJS', helvetica, arial, serif;
}

body {
    font-family: var(--font);
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    background-color: #f9f9f9;
}

/* Andere CSS regels voor navigatie, hero section, music player, en articles section */
```
`mediaqueries & nesting`

```css
@media (min-width: 768px) {
    .skewed {
        transform: skewY(20deg);
    }
    .hero h1 {
        font-size: 4rem;
    }  
    .hero p {
        font-size: 1.8rem;
    }
    #bb-logo {
        right: 16em;
    }
    #beat-visualizer{
        display: none;
    }
    .articles ul{
        flex-wrap: wrap;
        justify-content: center;

    }
}

@media (min-width: 1024px) {
    .skewed {
        transform: skewY(0deg);
    }
    .hero h1 {
        font-size: 4.5rem;
        line-break: anywhere;
        text-decoration: underline;
    }
    .hero p {
        font-size: 2rem;
    }
    #bb-logo {
        display: none;
    }
    #beat-visualizer{
        display: none;
    }
    .articles ul{
        flex-wrap: wrap;
        justify-content: center;

    }
    #logo-white{
        display: block;
        width: 600px;
        height: auto;
        display: block;
        position: relative;
        bottom: 3.5em;
        left: 28em;
      
    }
    .musicplayer{
        background-color: var(--primary-clr)
    }
    
#play-pause-button:after {
    content: "";
    background-color: rgb(158 196 193);
    width: 100%;
    z-index: -1;
    position: absolute;
    height: 100%;
    top: 7px;
    left: 7px;
    transition: 0.2s;
} 
.articles li {
    width: calc(50% - 1rem); /* Twee kolommen met een kleine ruimte ertussen */
}
}
@media (min-width: 1440px){
   #logo-white{
        left:42em;
    }
}
```

## Progressive enhancement 