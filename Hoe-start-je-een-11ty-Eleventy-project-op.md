### Stap 1: Installeer Node.js en npm

Als je nog geen Node.js en npm geïnstalleerd hebt, download en installeer dan Node.js via [nodejs.org](https://nodejs.org/). npm wordt automatisch mee geïnstalleerd.

### Stap 2: Maak een nieuwe projectmap
Maak een nieuwe map/directory aan voor je 11ty-project (mkdir/make directory) en ga naar die map in de terminal (cd directory):

```
mkdir mijn-11ty-project
cd mijn-11ty-project
```

### Stap 3: Initialiseer een nieuw npm-project
Om een nieuw npm-project aan te maken en een package.json-bestand op te zetten, voer je het volgende commando uit in de terminal:

```
npm init -y
```
### Stap 4: Installeer 11ty
Installeer 11ty als framework:

```
npm install @11ty/eleventy --save-dev
```

### Stap 5: Maak de basisbestanden aan
Maak nu een eenvoudige bestandsstructuur om je 11ty-site op te bouwen. Bijvoorbeeld:

```
.
├── src
│   ├── index.md
│   ├── about.md
│   └── _includes
│       └── base.njk
└── .eleventy.js
```
`src/index.md` en `src/about.md` zijn voorbeeldcontentbestanden die ` je kan gebruiken als pagina’s.

`_includes/base.njk` is je basislayout voor de site, waarin je bijvoorbeeld de header, footer en basisopmaak kunt instellen.

`.eleventy.js` is je configuratiebestand waarin je enkele instellingen voor 11ty kunt vastleggen.


Stap 6: Voeg content en een layout toe
In index.md kun je bijvoorbeeld de volgende content zetten:

```
---
layout: base.njk
title: Home
---

# Welkom bij mijn 11ty-site
Dit is de startpagina.
In _includes/base.njk zet je de HTML-structuur van je layout, zoals deze:

<html>
Code kopiëren
<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ title }}</title>
</head>
<body>
    <header>
        <h1>{{ title }}</h1>
    </header>
    <main>
        {{ content | safe }}
    </main>
    <footer>
        <p>&copy; 2024 Mijn 11ty-site</p>
    </footer>
</body>
</html>
```
Hierin wordt `{{ content }}` ingevuld met de pagina-inhoud, en `{{ title }}` met de titel die je in de Markdown-bestanden instelt.


### Stap 7: Stel de build-map in

Stel in `.eleventy.js` de output-directory in. Standaard worden de gegenereerde bestanden geplaatst in _site, maar je kunt het aanpassen. Voeg dit toe aan `.eleventy.js`:

```
javascript

module.exports = function (eleventyConfig) {
  return {
    dir: {
      input: "src",
      output: "dist"
    }
  };
};
```

### Stap 8: Voeg npm-scripts toe om 11ty te starten
In `package.json` kun je scripts toevoegen om 11ty eenvoudig te starten en je site te bouwen. Voeg deze scripts toe:

```
package.json

"scripts": {
  "build": "npx @11ty/eleventy",
  "serve": "npx @11ty/eleventy --serve",
  "watch": "npx @11ty/eleventy --watch"
}
```

```
npm run build bouwt de site in de output-map (dist).
npm run serve start een lokale server op http://localhost:8080.
npm run watch bouwt automatisch opnieuw bij wijzigingen.
```
### Stap 9: Start de lokale server
Om je 11ty-site lokaal te bekijken, start je de server:
```
npm run serve
Ga naar http://localhost:8080 om je site te bekijken.
```

### Stap 10: Pas de site aan en bouw verder
Vanaf hier kun je content toevoegen, CSS en JS-bestanden maken, en de templating-mogelijkheden van 11ty verder verkennen!

### CSS toevoegen
Voeg CSS toe aan je project
Maak een CSS-bestand aan, bijvoorbeeld main.css, en zet dit in een css-map binnen je src-directory:

```
src/
├── css/
│   └── main.css
├── index.md
├── about.md
└── _includes/
    └── base.njk
```

Om ervoor te zorgen dat 11ty het CSS-bestand kopieert naar de output-map, voeg je een kopieer-instructie toe in .eleventy.js:

de `addPassthroughCopy`verstuurt een kopie van de css naar de public/waar de client het binnen krijgt.


```
.eleventy.js

module.exports = function(eleventyConfig) {
  // Kopieer de `css` map naar de output map
  eleventyConfig.addPassthroughCopy("src/css");

  return {
    dir: {
      input: "src",
      output: "dist"
    }
  };
};
```

