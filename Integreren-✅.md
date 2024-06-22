# Integratiefase

_In de integratiefase heb ik verschillende methoden en technieken gebruikt om mijn website live te zetten. Hieronder leg ik stap voor stap uit hoe ik dit heb gedaan en welke commando's ik in de terminal heb gebruikt._

[Live link website BNR](https://proof-of-concept-0ln5.onrender.com/)
***

## Stappen 🚶‍♂️ 

1. Ik heb de benodigde dependencies geïnstalleerd om ervoor te zorgen dat de applicatie correct werkt.

```bash
npm install
```

2. Vervolgens heb ik Express geïnstalleerd.

```bash
npm install express
```

3. Ik heb ook Nodemon geïnstalleerd. Dit zorgt ervoor dat de server automatisch opnieuw opstart bij wijzigingen.

```bash
npm install --save-dev nodemon
```

4. In het package.json bestand heb ik het startscript aangepast om Nodemon te gebruiken.

```bash
"scripts": {
    "dev": "nodemon server.js",
    "start": "node server.js"
}
```

5. Om de server lokaal te testen voordat ik het live zette heb ik de colgende commandos gebruikt:

```bash
npm start
npm run dev
```

***

## Live zetten via render

Tot slot heb ik mijn website live gezet via Render. Render is een cloud platform dat het eenvoudig maakt om webapplicaties te hosten.

[Guide to deploy ur site on render](https://mui.com/toolpad/studio/how-to-guides/render-deploy/)

