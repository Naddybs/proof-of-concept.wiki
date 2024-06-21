# Ontwerpfase BNR BUSINESS BEATS

_In mijn ontwerpfase richt ik mij op het creëeren van een gebruikerservaring die niet alleen visueel aantrekkelijk is, maar ook functioneel en toegankelijk voor alle gebruikers. Hierbij wil ik dus rekening houden met de implementatie van de huisstijl, progressive enhancement en toegankelijkheid._

_zie living styleguide_

***

### Ontwerpprincipes:
<details><summary>Zie ontwerpprincipes</summary>

`Huisstijl`

Bij het ontwerpen houd ik rekening met de huisstijl van BNR. Ik gebruik dus consistente kleuren en andere stijlelementen die overeenkomen met de visuele identiteit van BNR.

`Progressive enhancement`

Tijdens het ontwerpen houd ik rekening met dat de core functionality (muziek player) voor alle gebruikers beschikbaar is ongeacht hun browser of apparaat. Dus een standaard audio format die beschikbaar is met HTML en dan progressively enhancen met css en javascript.

`Toegankelijkheid`

Toegankelijkheid staat centraal in mijn ontwerpproces. De kleuren die ik gebruik moeten voldoende contrast hebben tussen tekst en achtergrond. 
</details>

## Ontwerpmethode

### Hi-fi & lo-fi schetsen + breakdown
> In mijn ontwerpproces maak ik gebruik van zowel hi-fi als lo-fi schetsen.

`Lo-fi schetsen`

Ik ben allereerst begonnen met lo-fi schetsen te maken. Dit heb ik gedaan om snel ideeën te genereren en verschillende lay-out opties te verkennen om een beeld te krijgen van de basisstructuur van de pagina. Dit heb ik gedaan aan de hand van verschillende schermformaten.

<img width="700" alt="Schermafbeelding 2024-06-21 om 17 15 12" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/84866987-da31-47ee-964e-a499b9ca5242">

- Ik heb gekozen voor een simpele lay-out die bestaat uit; een navigatiebar, hero-section, een section voor de muziekplayer, en een nieuwsartikelen section. 

`Hi-fi schetsen`

Nadat ik de lo-fi schetsen heb gemaakt, ging ik de details meer uitwerken in hi-fi schetsen. Dit helpt mij om een beeld te krijgen van hoe het uiteindelijke eindproduct eruit zal zien. 

<img width="700" alt="Schermafbeelding 2024-06-21 om 15 58 43" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/fe794338-7a6a-4a31-8ada-792e5a582e83">

- _Om mijn gedachten en processen verder te verkennen_, heb ik hiervan een breakdownschets gemaakt. Ik heb elk onderdeel geanalyseerd en elementen toegevoegd om een beeld te krijgen van hoe ik het ga `bouwen`. 

`Uml diagram en breakdown server.js`

<img width="700" alt="Schermafbeelding 2024-06-21 om 15 58 26" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/3f3a460a-54c0-45f3-9286-f8ba925671ae">


### Implementeren van de huisstijl
Om een beter beeld te krijgen van hoe ik de huisstijl wil implementeren en mijn eigen design wil vormen heb ik ook online designs gemaakt.


<img width="400" alt="Schermafbeelding 2024-06-21 om 15 27 39" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/94eb2bdb-e38d-4755-8e27-4b0f2c72a492">

<img width="400" alt="Schermafbeelding 2024-06-21 om 15 27 13" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/dbe71e8f-f539-443d-afac-6e870f2ee694">

### Wireflow interactie
Direct onder de hero section plaats ik de musicplayer. Dit is een interactieve section waar gebruikers muziek kunnen afspelen en pauzeren. De plaatsing zorgt ervoor dat de musicplayer snel toegankelijk is zonder te veel scrollen.

<img width="700" alt="Schermafbeelding 2024-06-21 om 17 15 37" src="https://github.com/Naddybs/proof-of-concept/assets/144009698/9acd8f9c-01f3-49a6-a916-b661600b08ce">

1. zero state, je ziet de hero section en de muziek player section. Als javascript en css is uitgeschakeld, wil ik dat de standaard audio element wordt weergegeven. Anders wil ik dat je een aangepaste play button ziet.

2. Click-event/ active state, zodra de gebruiker klikt op de play button zie je een pause icoon. Dit ga ik doen met JavaScript.

3. Sticky header, zodra de gebruiker verder scrolt naar de nieuwsartikelen, blijft de muziek player section geplakt aan de bovenkant. Ik kies hiervoor zodat de basisfunctionaliteit altijd toegankelijk is voor de gebruiker.
