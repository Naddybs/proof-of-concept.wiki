# Bouwfase BNR BUSINESS BEATS

## Code conventies & principes

### Principes
* `Toegankelijkheid:` Ervoor zorgen dat de code toegankelijk is voor mensen met verschillende niveaus van waardigheden en beperkingen, zorgen voor een inclusieve web omgeving.
* `Progressive enhancement:` Werken in lagen. Eerst de website bouwen met een core functionality die werkt zonder JS of CSS. Daarna geleidelijk verbeteringen toe voegen voor gebruikers met geavanceerdere browsers of devices.
* `Performance:` Website testen op performance en denken aan hoe snel je website en onderdelen daarvan worden geladen.
* Responsiveness: Ervoor zorgen dat de code zich aanpast aan verschillende schermformaten, voor een goede gebruikerservaring ongeacht het apparaat waar ze het op bekijken.
* `DRY methode:` DRY methode toevoegen om herhaling in de code te minimaliseren. Herbruikbare componenten gebruiken en code zo kort mogelijk houden.
* `Nesting & semantiek:` Behoudt code structuur door het gebruik van nesting en elementen gebruiken met semantische waarde.
* `Clientside scripting`
* `Code refactoring:` Opschonen van code structuur

### Conventies
* `Browsercompatibiliteit:` Zorg ervoor dat de website goed werkt in verschilende webbrowsers en op vercshilende devices door gebruik te maken van goede HTML CSS en JS. Hierbij de website testen op browserstack en mogelijke issues ontdekken en de website hierdoor verbeteren.
* `Consistente structuur & naamgeving:` Zorg ervoor dat de code netjes is gestructureerd met consistente inspringingen zodat het gemakkelijk is te lezen en te begrijpen. Zorg voor duidelijke logische benamingen aan classes en id's zodat het gemakkelijker is om te begrijpen waar elk element voor sttaat en hoe het wordt gebruikt ind e code.
* `Comments:` Voeg commentaar toe aan de code om te verklaren/uit te leggen wat het doet. Dit helpt jou en andere om je code te begrijpen.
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
(...)
```

***

`DRY CSS & nesting`

```css
.articles li .article-meta .author,
.articles li .article-meta .date {
    margin: 0;
}

...

.articles li h2 {
    font-size: 1.6rem;
    margin: 1rem 0 0.5rem;
    color: white;
    & a{
        text-decoration: none;
        color: inherit;
        transition: color 0.3s;
    }
}
```

***
##  `Clientside scripting- musicplayer interaction`

`Interactie toevoegen met JavaScript`

`Deze JavaScript code zorgt ervoor dat je op de website audio kunt afspelen, pauzeren en het volume kan aanpassen via `
`knoppen en een slider. Hieronder leg ik gedetailleerd uit hoe de code werkt.`

```JavaScript 
document.addEventListener("DOMContentLoaded", function() { ... });
```
`DOMContentLoaded EventListener:` Hiermee wordt gewacht totdat het document volledig is geladen voordat de binnenkant van de functie wordt uitgevoerd.

`Variabelen definiëren`

```JavaScript 
const audio = document.getElementById("audio");
const playPauseButton = document.getElementById("play-pause-button");
const volumeControl = document.getElementById("volume");
const volumeButton = document.getElementById("volume-button");
let isPlaying = false;
```

- `Const` is een keyword om een constante variabele te declareren, die kan dus niet opnieuw worden toegewezen
- `let` is een keyword om een variabele te declareren die wel opnieuw kan worden toegewezen.
- Met de `document.getElementById` methode wordt een element geselecteerd op basis van zijn gegeven id

In dit geval worden referenties naar de HTML elementen met de gegeven `id's` opgeslagen in de `variabelen`; `audio, playPauseButton, volumeControl en volumeButton`. 
- De variabele `isPlaying` wordt gebruikt om bij te houden of de audio momenteel` speelt (true) of niet (false)`

`SVG iconen definiëren`

```JavaScript 
const playIcon = `
    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="#FFD200" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="icon icon-tabler icons-tabler-outline icon-tabler-player-play">
        <path stroke="none" d="M0 0h24v24H0z" fill="none"/>
        <path d="M7 4v16l13 -8z" />
    </svg>`;
const pauseIcon = `
    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="#FFD200" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="icon icon-tabler icons-tabler-outline icon-tabler-player-pause">
        <path stroke="none" d="M0 0h24v24H0z" fill="none"/>
        <path d="M6 5m0 1a1 1 0 0 1 1 -1h2a1 1 0 0 1 1 1v12a1 1 0 0 1 -1 1h-2a1 1 0 0 1 -1 -1z" />
        <path d="M14 5m0 1a1 0 0 1 1 -1h2a1 0 0 1 1 1v12a1 1 0 0 1 -1 1h-2a1 1 0 0 1 -1 -1z" />
    </svg>`;
```
Hier worden twee svg iconen gedefinieerd als `strings`: één voor de play knop (playIcon) en één voor de pause knop (pauseIcon).
- Een string is een stuk tekst, die gebruik je om tekstuele informatie op te slaan en te manipuleren.

`EventListener voor play/pause button`
```JavaScript 

playPauseButton.addEventListener("click", () => {
    if (isPlaying) {
        audio.pause();
        playPauseButton.innerHTML = playIcon;
    } else {
        audio.play();
        playPauseButton.innerHTML = pauseIcon;
    }
    isPlaying = !isPlaying;
});
```
Wanneer op de playPausebutton wordt geklikt, controleert de functie of de audio afspeelt. Als de audio speelt, pauzeert het de audio en verandert het icoon naar playIcon. Als de audio niet speelt, start het de audio en verandert het icoon naar pauseIcon. Vervolgens wordt de waarde van de isPLaying omgekeerd.

-` if` (isPlaying) { ... } `else` { ... }: Een `if-else statement` die controleert of de audio momenteel speelt.

- `audio.pause()`: Pauzeert de audio.

- `audio.play()`: Speelt de audio af.

- `playPauseButton.innerHTML`: Zet de HTML inhoud van de knop naar het icoon (play of pause).

- `isPlaying = !isPlaying`: Togglet de waarde van isPlaying naar het tegenovergestelde.

`EeventListener voor volume control`

```JavaScript
volumeControl.addEventListener("input", () => {
    audio.volume = volumeControl.value / 100;
});
```
Wanneer de waarde van de volumeControl slider verandert, wordt de volume van het audio element aangepast aan de hand van de nieuwe waarde.

`EventListener voor volume knop`

```JavaScript 
volumeButton.addEventListener('click', () => {
    volumeControl.style.display = volumeControl.style.display === 'block' ? 'none' : 'block';
});

```
Wanneer op de volumeButton wordt` geklikt`, wordt de `zichtbaarheid `van de `volumeControl slider` afgewisseld tussen `zichtbaar (block) `en `verborgen (none)`.
- `style.display, de display stijl van een element die bepaalt of het element wordt weergegeven of verborgen.
- `=== 'block' ? 'none' : 'block'`, dit is een ternary operator die controleert of de huidige display stijl block is en deze omzet naar none of andersom

_wat is een ternary operator?_

een ternary operator is een korte manier om een if else statement te schrijven. Het is een handige manier om één regel code te schrijven die een waarde aan een variabele toekent op basis van een voorwaarde.

dit is de basisstructuur van een ternary operator:

```JavaScript 
voorwaarde ? waardeAlsWaar : waardeAlsOnwaar;
```
- voorwaarde: de conditie die je wil controleren
- waardeAlsWaar: de waarde die wordt toegewezen als de voorwaarde waar (true) is.
- waardeAlsOnwaar: de waarde die wordt toegewezen als de voorwaarde onwaar (false) is.


***

## Progressive enhancement 

Bij het ontwerpen van mijn website heb ik rekening gehouden met PE. Ik wil ervoor zorgen dat de basisfunctionaliteit van de website (Musicplayer) beschikbaar is voor alle gebruikers, zelfs als ze verouderde browsers gebruiken of JavaScript hebben uitgeschakeld. Mijn website bouw ik in lagen.

- Basisfunctionaliteit: HTML en CSS zorgen ervoor dat de inhoud en bassistijl beschikbaar zijn voor alle gebruikers.
- Geavanceerde functionaliteit: JavaScript voegt interactiviteit tie coor gebruikerd met modernere browsers.

1. `Basisfunctionalitwit en data`
- Doel: zorgen dat alle data beschikbaar is en de kernfunctionaliteit werkt.

```html
 <audio id="audio" src="<%= mp3 %>"></audio>
```
```html
<ul>
      <% articles.forEach(function(article) { %>
        <li>
          <h2><a href="<%= article.url %>"><%= article.title %></a></h2>
          <p><%= article.description %></p>
          <img src="<%= article.photo.URL %>" alt="<%= article.title %>" style="width: 200px;">
        </li>
      <% }); %>
    </ul>
```
<img width="832" alt="Schermafbeelding 2024-06-22 om 05 00 59" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/4daa0955-fc2b-4211-9844-584831adf2bf">

<img width="828" alt="Schermafbeelding 2024-06-22 om 05 01 39" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/b48e6bcc-4c41-42b4-b422-82ebfc514305">



2. CSS- visuele verbeteringen
<img width="1025" alt="Schermafbeelding 2024-06-13 om 23 56 15" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/afa4d768-b786-488f-9194-354e3cf8b7d1">

<img width="1058" alt="Schermafbeelding 2024-06-22 om 05 27 34" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/2a10a93b-eb64-4a36-9ae4-ff20c35f0f50">

<img width="808" alt="Schermafbeelding 2024-06-22 om 05 28 03" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/8400eb8b-de6f-4172-9994-6b6cb9cecbb7">

<img width="409" alt="Schermafbeelding 2024-06-22 om 05 30 18" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/2ad56a62-c6b5-49db-b28c-1ecd5df20188">

<img width="408" alt="Schermafbeelding 2024-06-22 om 05 31 26" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/b3d76784-2118-4d8e-a4d8-335650024090">

<img width="808" alt="Schermafbeelding 2024-06-22 om 05 31 52" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/28ace8d7-40c3-4988-8e4b-4424ec403091">

<img width="1440" alt="Schermafbeelding 2024-06-22 om 05 32 09" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/9f3f7a46-4d86-4b1b-97a5-1ba694512e25">

<img width="1440" alt="Schermafbeelding 2024-06-22 om 05 32 33" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/54de9b1d-5225-40c8-8edb-ee1c766e8f28">



3. `JavaScript functionaliteitsverbetering`
- Doel: interactiviteit en gebruiksvriendelijkheid verbeteren. Met JavaScript heb ik de audioplayer verbeterd

<img width="501" alt="Schermafbeelding 2024-06-22 om 05 33 29" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/a21fb59b-3ed4-4286-b17a-26c828e8445e">

Ik heb de functionaliteit toegevoegd om de audio te starten en te stoppen wanneer op de knop wordt gedrukt.
- Ook heb ik een volumeregelaar toegevoegd waarmee de gebruiker de volume kan aanpassen
- Visuele feedback, de knoppen veranderen van icoon (play/pause) afhankelijk van de status van de radio

In de html code heb ik het standaard audio element toegevoegd. Dit bevat ingebouwde controls voor afspelen, pauzeren en volumeregeling, die werken zonder JavaScript. Door het gebruik van het standaard audio element met het controls attribuut heb ik ervoor gezorgd dat de kernfunctionaliteit van de website werkt zonder JavaScript. Dit is een belangrijk aspect van PE, omdat het ervoor zorgt dat de website toegankelijk en functioneel is voor veel gebruikers, ongeacht hun browserinstellingen.