# Custom Properties

Pas custom properties toe en breng structuur aan in een CSS file.

## Analyseren

Voor deze opdracht over custom properties heb ik gekeken naar forms en buttons van de Living Styleguide van OBA. Dit omdat hier al duidelijke voorbeeldcode bij staat en ik weet dat deze elementen vaak voorkomen op mijn website. Ik kan hier custom properties gebruiken voor kleur, font-sizes, padding, margin, en border-radius.

## Ontwerpen
Aan de hand van deze ontwerpen van de Living Styleguide ga ik o.a. een zoekbalk en andere elementen maken.
Voor deze properties kan ik ook custom properties maken.

![image](https://github.com/Annevd/look-and-feel-custom-properties/assets/144004647/eade2cf8-c399-4da0-b4c9-f6f50854f8ef)

## Bouwen

Voor deze opdracht heb ik een zoekbalk, text input en een button uit de styleguide gemaakt.

![image](https://github.com/Annevd/look-and-feel-custom-properties/assets/144004647/2ab6b087-d84a-4010-944d-5c665dbedc6a)

**Dit zijn de custom properties die ik gebruikt heb:**

```CSS
:root {
    /* Technisch */
    --padding-01: 0.5rem 0.75rem;
    --margin-label: 1rem;
    --border-radius: 0.75rem;

    /* Kleur */
    --body-color: #e4e9f7;
    --text-color:  #3a3b3c;

    /* Font */
    --font-size-standard: 1rem;
}
```
Op bijna alle forms en buttons gebruik ik dezelfde padding waardes en heb ik dus daarvoor een custom property ```--padding-01``` aangemaakt.
De property ```--margin-label``` gebruik ik in dit geval vaak om een ```margin-right``` van ```1rem``` toe te passen op icons en labels die bij forms gebruikt worden. Ook gebruik ik voor consistentie op alles dezelfde ```border-radius``` dus daarvoor heb ik ook een custom property.

Daarnaast heb ik een custom property voor de achtergrondkleur en de tekst kleur en tot slot een custom property voor de standaard font-size van 16px omdat deze vaak voorkomt.

* **Voorbeeld van ```--body-color``` en ```--text-color```:**
```CSS
body {
    background-color: var(--body-color);
    color: var(--text-color);
}
```

* **Voorbeeld van ```--padding-01``` en ```--border-radius```:**
```CSS
form.search {
    display: flex;
    align-items: center;
    margin-bottom: 2.5rem;
    max-width: 15rem;
    padding: var(--padding-01);
    border-radius: var(--border-radius);
    background: white;
}
```

* **Voorbeeld van ```--margin-label```:**
```CSS
form.search i {
    margin-right: var(--margin-label);
    font-size: 1.25rem;
}
```

* **Voorbeeld van ```--font-size-standard```:**
```CSS
.search input {
    font-size: var(--font-size-standard);
    font-family: AvenirMedium, Arial;
    outline: none;
    border: none;
}
```

* **Voorbeeld van ```--padding-01``` ```--border-radius``` ```--font-size-standard``` en ```--text-color``` op 1 element:**
```CSS
button {
    padding: var(--padding-01);
    border: none;
    border-radius: var(--border-radius);
    background: white;
    font-family: AvenirMedium, Arial;
    font-size: var(--font-size-standard);
    color: var(--text-color);
    box-shadow: 3px 3px 2px rgb(187, 187, 187);
    cursor: pointer;
}
```

Ook heb ik aan de hand van een media-query een darkmode ingesteld voor mensen die een donkere browser aan hebben staan.

* **Voorbeeld dark mode met media query:**
```CSS
@media screen and (prefers-color-scheme: dark) {
    body {
      --body-color: #18191a;
      --text-color: #ccc;
    }
  }
```

### HTML & CSS Zoekbalk, text input en button
```HTML
<body>
    <main>
        <form class="search">
            <i class="bx bx-search icon"></i>
            <input type="text" placeholder="Zoek..">
        </form>

        <form class="input">
            <label class="label" for="label">Label</label>
            <input type="text" id="label" placeholder="placeholder">
        </form>

        <button>Button</button>
    </main>
</body>
```
```CSS
/* Custom properties */

:root {
    /* Technisch */
    --padding-01: 0.5rem 0.75rem;
    --margin-label: 1rem;
    --border-radius: 0.75rem;

    /* Kleur */
    --body-color: #e4e9f7;
    --text-color:  #3a3b3c;

    /* Font */
    --font-size-standard: 1rem;
}

body {
    background-color: var(--body-color);
    color: var(--text-color);
}

/* Zoekbalk */

form.search {
    display: flex;
    align-items: center;
    margin-bottom: 2.5rem;
    max-width: 15rem;
    padding: var(--padding-01);
    border-radius: var(--border-radius);
    background: white;
}

form.search i {
    margin-right: var(--margin-label);
    font-size: 1.25rem;
}

.search input {
    font-size: var(--font-size-standard);
    font-family: AvenirMedium, Arial;
    outline: none;
    border: none;
}

/* Text input */

form.input {
    display: flex;
    align-items: center;
    margin-bottom: 2.5rem;
}

form.input input {
    padding: var(--padding-01);
    border-radius: var(--border-radius);
    border: none;
    outline: 0;
    font-family: AvenirMedium, Arial;
    font-size: var(--font-size-standard);
}

form.input label {
    margin-right: var(--margin-label);
    font-family:  Verdana, Arial, Helvetica, sans-serif;
}

/* Button */

button {
    padding: var(--padding-01);
    border: none;
    border-radius: var(--border-radius);
    background: white;
    font-family: AvenirMedium, Arial;
    font-size: var(--font-size-standard);
    color: var(--text-color);
    box-shadow: 3px 3px 2px rgb(187, 187, 187);
    cursor: pointer;
}

/* Als de gebruiker dark mode gebruikt: */

@media screen and (prefers-color-scheme: dark) {
    body {
      --body-color: #18191a;
      --text-color: #ccc;
    }
  }
```

### Structuur in CSS

Om mijn CSS structuur te geven maak ik gebruik van verschillende principes. 

Ik hou mij zoveel mogelijk aan DRY: Don't Repeat Yourself. 
Waar mogelijk gebruik ik daarom altijd shorthand bij CSS properties en bij meerdere selectors met dezelfde properties zet ik de selectors naast elkaar. Daarnaast maak ik gebruik van classes met duidelijke classnames zoals ```.search``` voor bijvoorbeeld de zoekbalk.
Tot slot maak ik altijd gebruik van comments om dingen te verduidelijken en mijn CSS te verdelen in categorieën zoals navigatie, zoekbalk, filters, etc.

Ik orden mijn CSS op dezelfde volgorde als mijn HTML. Dus als eerst de header/navigatie, dan de titel, main, etc.

De properties deel ik altijd in op categorie. Display properties zoals ```display:flex``` ```flex-direction:...``` zet ik bovenaan. Daarna volgen properties die te maken hebben met het box-model zoals margin, padding, etc. Vervolgens andere technische properties zoals borders, border-radius en tot slot kleuren, fonts, etc.

* **Voorbeeld uit mijn OBA website:**
```CSS
.mode {
    display: flex;
    margin: 0.5rem;
    padding: 0.75rem 0.5rem;
    border-radius: var(--border-radius);
    color: var(--text-color);
    background-color: var(--primary-color-light);
    transition: var(--tran-05);
}
```