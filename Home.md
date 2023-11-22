Welcome to the look-and-feel-custom-properties wiki!

# Custom Properties

inhoud

## Analyseren

Voor deze opdracht over custom properties heb ik gekeken naar forms en buttons van de Living Styleguide van OBA. Dit omdat hier al duidelijke voorbeeldcode bij staat en ik weet dat deze elementen vaak voorkomen op mijn website. Ik kan hier custom properties gebruiken voor kleur, font-sizes, padding, margin, en border-radius.

## Ontwerpen

Teken zo nodig een breakdown-schets om duidelijk te krijgen wat je gaat coderen. Teken de elementen die je gaat maken, maak aantekeningen voor de HTML, de CSS en welke Custom properties je gaat toepassen. Gebruik de Living Styleguide met code voorbeelden...

## Bouwen


Maak voor een aantal huisstijl elementen de HTML en CSS. Structureer de CSS met custom properties, pas een goede structuur toe en gebruik conventies zoals DRY, leesbaarheid van de code en naamgeving.


Beschrijf in de wiki van de leertaak welke structuur jij toepast in jouw CSS bestand; leg de custom properties uit die je hebt gebruikt en welke principes je hebt toegpast om de CSS te structureren.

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

Ook heb ik aan de hand van een media-query een darkmode ingesteld voor mensen die een donkere modus aan hebben staan.

Hoe heb ik het gestructureerd?