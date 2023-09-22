### Analyseren
***

Ik heb de tijd genomen om de officiële documentatie van Svelte en Prismic zorgvuldig te bestuderen. Deze documentatie is beschikbaar op de volgende locaties:

* [Svelte Documentatie](https://svelte.dev/docs/introduction)

* [Prismic Documentatie](https://prismic.io/docs/svelte-install)

Door deze documentatie te bestuderen, heb ik geleerd hoe ik Svelte kan gebruiken, een JavaScript-framework voor het bouwen van gebruikersinterfaces, en hoe ik Prismic kan integreren, een contentbeheersysteem dat kan worden gebruikt om de inhoud van mijn website te beheren.

### Ontwerpen
***

In de ontwerpfase heb ik Figma gebruikt om mijn visitekaartje te creëren. Dit platform stelde me in staat om mijn ideeën visueel tot leven te brengen en alle details zorgvuldig af te stemmen. Als persoonlijke touch ontwierp ik mijn eigen logo en koos ik voor de kleuren roze en paars, omdat ik deze kleuren aantrekkelijk vind. Deze kleurkeuze weerspiegelt mijn eigen smaak en stijl. Je kunt mijn volledige ontwerp [hier](https://www.figma.com/file/1oipWQUC7EAIkGbEuc5C9N/Profile-Card?type=design&node-id=0%3A1&mode=design&t=akW8LjzJVDVcIQuD-1) bekijken. 

<img width="800" alt="Schermafbeelding 2023-09-13 om 23 45 08" src="https://github.com/rosahoffer/your-tribe-for-life-profile-card/assets/112861375/9acc4584-34cb-46cf-8b43-c8d5eb5ac55a">


Om de overgang van ontwerp naar code soepel te laten verlopen, maakte ik een breakdownschets. Hiermee kon ik de structuur en de specifieke elementen definiëren die ik moest coderen om mijn ontwerp tot leven te brengen.

<img width="500" alt="Schermafbeelding 2023-09-14 om 15 07 51" src="https://github.com/rosahoffer/your-tribe-for-life-profile-card/assets/112861375/683a61eb-5cd0-4d00-9148-3430bd208dd0">

### Bouwen

***

Toen ik begon met mijn visitekaartje, stond ik voor een behoorlijke uitdaging. Gelukkig kon ik altijd op mijn klasgenoot Ralph rekenen, die slechts een Teams-oproep verwijderd was. Ralph was een grote hulp bij het opzetten van Svelte en Prismic, wat me de basis gaf om aan de slag te gaan. Hij nam me mee door het proces van het schrijven van code in page.server.js, en ik was dankbaar dat hij me hierbij heeft geholpen. Hier is een blik op wat we samen deden (zie screenshot van de code hieronder):

* Dit stukje code wordt  gebruikt om inhoud van een Prismic CMS op te halen en in een webapplicatie te gebruiken.

**_Prismic data ophalen_**

```js
import { createClient } from "$lib/prismicio"

export async function load({fetch, request}){
    const client = createClient({fetch, request})
    const document = await client.getByUID('homepage','homepage')
    return document.data
}

```

Daarna ben ik begonnen met het opzetten van mijn eigen database met custom types en slaagde erin om deze in mijn code te integreren. Dit is een fragment van mijn code waarin ik dit deed:

**_Data verwerking in HTML_**

```html

<ul class="social-icons">
                <li>
                    <a href="{data.linkedin}"><i class="fa fa-linkedin"></i></a>
                </li>
                <li>
                    <a href="{data.instagram}"><i class="fa fa-instagram"></i></a>
                </li>
                <li>
                    <a href="{data.instagram}"><i class="fa fa-github"></i></a>
                </li>
            </ul>
```

Ondanks mijn inspanningen kon ik echter niet zelfstandig een afbeelding laden. In mijn oorspronkelijke plannen had ik dit geschetst met een 'for each'-benadering, maar het lukte me niet om dit zelf te implementeren. Een ander hoogtepunt was het bouwen van een animatie om mijn logo te laten zien. Dit heb ik gedaan met behulp van keyframes. Dit heb ik gedaan door middel van een [bron](https://codepen.io/Mestika/pen/KVXVWE) op CodePen Hier is een voorbeeld van de keyframes die ik heb gemaakt:

**_Logo animatie_**

```css

@keyframes init {
        0% {
            width: 0;
            height: 0;
        }
        100% {
            width: 4rem;
            height: 4rem;
            opacity: 1;
        }
    }

    @keyframes moveDown {
        0% {
            top: 50%;
        }
        50% {
            top: 40%;
        }
        100% {
            top: 100%;
        }
    }

    @keyframes moveUp {
        0% {
            top: 100%;
        }
        50% {
            top: 40%;
        }
        100% {
            top: 50%;
        }
    }

    @keyframes zoom {
        100% {
            width: 95%;
            height: 97%;
            border-radius: 5px;
            background-color: var(--primary);
        }
    }
```

### Integreren

***


Voor de integratie van mijn visitekaartje koos ik voor het platform Vercel. Dit bleek een handige keuze te zijn, en ik wil graag delen hoe ik dit deed.

Eerst ging ik naar Vercel en logde ik in met mijn GitHub-account. Het was vrij eenvoudig om mijn GitHub-repo aan Vercel te koppelen. Hier is een blik op hoe dat eruitzag (zie screenshot van het deployen op Vercel hieronder):

<img width="800" alt="Schermafbeelding 2023-09-14 om 15 11 13" src="https://github.com/rosahoffer/your-tribe-for-life-profile-card/assets/112861375/1f3428e1-9f6b-4823-b28a-4474dbe890d1">

Nadat de integratie was voltooid, kreeg ik een live URL. Deze URL was cruciaal omdat ik deze kon gebruiken om mijn visitekaartje aan de wereld te tonen. Ik heb de live URL eenvoudigweg in mijn GitHub-repo onder 'About' geplakt.

### Testen

***


Eerlijk gezegd heb ik niet uitgebreid getest voor mijn visitekaartje, maar ik wil toch graag delen wat ik heb gedaan.

Ik begon met het bekijken van mijn visitekaartje op mijn laptop, maar wel in twee verschillende browsers, namelijk Arc en Chrome. Ik besloot het venster een beetje te verkleinen en te vergroten om te zien hoe het eruitzag op verschillende schermformaten. Het was belangrijk voor me dat mijn visitekaartje er op alle schermen goed uitzag.

Daarna wilde ik zeker weten dat mijn visitekaartje ook goed werkte op mobiele apparaten. Dus opende ik het op mijn iPhone om te controleren of alles soepel liep en of het er goed uitzag op een kleiner scherm.

Hoewel mijn testen niet erg uitgebreid waren, gaven ze me wel het vertrouwen dat mijn visitekaartje goed functioneerde op verschillende apparaten en schermformaten. In de toekomst zal ik zeker meer aandacht besteden aan uitgebreidere tests om de kwaliteit te waarborgen.



