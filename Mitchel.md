## Introduction

Tijdens de Meesterproef zal ik de kennis die ik tijdens het minor Web Design and Development heb geleerd, zo veel mogelijk toepassen. 

Dit project wordt in teamverband uitgevoerd. Het team bestaat uit 4 studenten van de opleiding Communication and Multimedia Design. De studenten zijn: Russell Numo, Ymaro Blue, Max van Liempdt en Mitchel Staal. 

Het project wordt uitgevoerd voor de opdrachtgever: Buurtcampus Oost. Buurtcampus Oost wilt een platform waarbij de cohesie tussen de buurtbewoners wordt vergroot. Dit platform moet een plek worden waar buurtbewoners elkaar kunnen ontmoeten en meer kunnen leren over het onderhouden van planten.

## Week 1

### Meeting

We begonnen week 1 gelijk met onze eerste meeting met de opdrachtgever Mariska Gunsing. Tijdens deze meeting hebben we de opdrachtgever beter leren kennen en hebben we de opdracht besproken. Hierbij kwam naar boven dat ze een applicatie wilde die de buurtbewoners helpt met het indentificeren van planten en een archive bij houdt van de planten die op dat moment beschikbaar stonden bij Buurtcampus Oost.
Het is namelijk de bedoeling dat bezoekers een plant kunnen ruilen, of doneren. Hier was alleen nog niet echt een systeem voor. 

### Framework

![Nextjs](images/nextjs.webp)

Na de meeting zijn we gaan uitzoeken hoe we dit project zouden aanpakken. Daar kwam het onderwerp framework naar boven. We werden geintroduceert aan het framework NEXT.js. Dit is een framework gebaseerd op React. Het is een framework dat server side rendering ondersteunt. Dit is een van de redenen waarom we voor dit framework hebben gekozen.

Het was voor mij wel vrijwel helemaal nieuw, dus het was nog even uitzoeken hoe dit tijdens het project ging lopen. 

### Debrief

Het was de bedoeling om na de meeting een debrief te sturen naar Mariska, omdat te kijken of we het goed hadden begrepen. Dit is de debrief die we hebben gestuurd:

[Debrief](https://docs.google.com/document/d/1lE0AXo-0XOLLCIuVtRYfRTGcv4wRMgx7cEFioW_k4Qg/edit?usp=sharing)

### Design

Voor het eerste design hadden op papier een aantal schetsen gemaakt. Deze schetsen hebben we later uitgewerkt in Figma. Dit is het eerste design dat we hebben gemaakt:

![Sketch_Mitchel](images/sketch1.jpeg)

Ik heb hier geprobeerd de volgende functionaliteiten in te verwerken:

| Functionaliteit | Beschrijving |
| --- | --- |
| Home pagina | Een pagina waarbij je een overzicht krijgt van een paar planten. |
| Planten overzicht | Een overzicht van alle planten die op dat moment beschikbaar zijn. |
| Planten detail pagina | Een pagina waarbij je meer informatie kan vinden over een specifieke plant. |
| Planten ruilen | Een pagina waarbij je een plant kan ruilen. |
| Planten indentificeren | Een pagina waarbij je een plant kan indentificeren. |

Toen we de schetsen onderling hadden besproken, hebben we een eerste design gemaakt in Figma. Dit is het eerste design van de home pagina dat ik had gemaakt:

![Figma_Mitchel](images/iteratie.5.png)

### Reflection 

Overal ging de week best snel voorbij, maar veel voortgang gemaakt over het design. Ik heb veel geleerd over NEXT.js en hoe je dit kan gebruiken. Het is vooral nog veel wennen en uitzoeken waar ik alles precies kan vinden, maar de introductie naar het werken met component based was wel interessant.

## Week 2

### Preparation

Ter voorbereiding op onze tweede meeting met onze opdrachtgever, wilde wij al een visueel prototype hebben waar zij naar kon kijken en een idee kon krijgen in welke richting we gingen. Deze meeting was in verband met een drukke agenda van de opdrachtgever verplaatst al een week opgeschoven. Dit zorgde ervoor dat we meer werk met minder feedback moesten opleveren.

![hifi](images/hifischermen.png)

Hier is de eerste iteratie van het visueel prototype te zien. We hebben hierbij de schetsen tot een hifi prototype uitgewerkt. We hebben geprobeerd zo veel mogelijk het 'natuurlijke' er in terug te brengen vandaar de groene kleuren en de planten.

### Redesign

Ik was niet tevreden met het huidige design die we hadden gemaakt. Daarom wilde ik een redign maken. Ik vond dat het gebruik van de groene kleur wat te overweldigend was en net niet 'natuurlijk' was. Het gaf meer een sombere, mos achtige sfeer. Ik wilde een meer frisse, natuurlijke sfeer creëren. Daarom heb ik een redesign gemaakt:

![redesign](images/hifischermen2.png)

In dit redesign heb ik gekozen om toch maar een witte achtergrond te gebruiken. Dit zorgt voor een frissere sfeer. Toch heb ik de groene kleur behouden, maar heb ik deze meer als accent kleur gebruikt. Ook heb ik bij dit redign het ruil proces toegevoegd. Dit was een functionaliteit die in het vorige design niet volledig zichtbaar was. Nu is het proces van het indentificeren van een plant, het ruilen van een plant en het doneren van een plant duidelijk zichtbaar.

### Reflection

Deze week was een drukke week. We moesten veel werk opleveren in een korte tijd. Dit zorgde ervoor dat we veel moesten samenwerken en veel moesten overleggen. Toch hebben we veel positieve feedback gekregen over het redesign tijdens de design review. Dit was een fijne bevestiging dat we op de goede weg zaten.

## Week 3

### Components 

Ik had mij in de vorige weken meer bezig gehouden met het design en de visuele aspecten van het project. Nu was het tijd om mij meer te focussen op de code. Mijn team was al veel bezig met de backend en de API. Ik heb mij voornamelijk bezig gehouden met de frontend. Ik begon met het maken van de input componenten. We wilde namelijk verschillende input types in onze form gebruiken. 

```javascript
import { useRef } from "react";
import styles from "./styles.module.scss";

export default function Input({ type, id, placeholder, value, updateForm, required = false }) {

    const inputRef = useRef();
    
    return (
        <input
            className={styles.input}
            type={type}
            id={id}
            placeholder={placeholder}
            ref={inputRef}
            onChange={() => updateForm(inputRef.current.value, id)} 
            value={value} 
            required={required}
        />
    );
}
```

Daarnaast heeft Ymaro de progressbar backend van de form opgezet en heb ik de styling toegevoegd. Hierbij moest ik denken aan hoe ik de bar per stap kon laten groeien en hoe ik de stappen kon laten zien. Dit heb ik gedaan door een `::before` pseudo element te gebruiken. Daarnaast heb ik voor de groeide bar `::after` gebruikt. Met een `active` class kon je zien welke stap je op dat moment was.

Het was een uitdaging om de progressbar te stylen. Ik heb veel moeten zoeken naar de juiste manier om dit te doen. Het was namelijk de bedoeling om uit te zoeken welke stap op dat huidige moment de `active` class had. Dit was opzich niet heel moeilijk, maar het positioneren van de bar bij elke stap. Uiteindelijk heb ik het volgende resultaat gekregen:

```css
nav.progress {
    ul {
        display: flex;
        justify-content: space-between;

        li {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.5rem;

            .step {
                $size: 2rem;

                display: grid;
                place-content: center;
                width: $size;
                height: $size;
                background-color: white;
                border-radius: 50%;
                font-weight: 700;
                color: #1D1B27;
                font-size: 20px;

                $position-top: 9.8rem;
                $position-left: 1.5rem;
                $bar-height: 15px;

                &::before {
                    content: "";
                    position: absolute;
                    top: $position-top;
                    left: $position-left;
                    height: $bar-height;
                    border-radius: 15px;
                    background-color: white;
                    z-index: -10;
                    right: 2rem;
                }

                &::after {
                    content: "";
                    position: absolute;
                    left: $position-left;
                    top: $position-top;
                    width: 15%;
                    height: $bar-height;
                    border-radius: 15px;
                    background-color: #00CD8E;
                    z-index: -1;
                }

                &.active {
                    background-color: #00CD8E;
                    color: white;
                }

                span {
                    position: absolute;
                    bottom: $size * -0.75;
                    color: #00CD8E;
                    font-size: 1rem;
                }
            }

            &:nth-of-type(2) {
                .step {
                    &.active {
                        &::after {
                            width: 35%;
                            z-index: -2;
                        }
                    }
                }
            }

```

### Responsive

We waren voornamelijk bezig met mobile first, omdat het in de eerste instantie een mobile application maken. Toch vond ik het wel handig als we tenminste een responsive design hadden. Dan zag het er ook netjes uit zag op een desktop. Daarom heb ik een media query toegevoegd die de layout aanpast op een desktop. Hier kwam ook het probleem dat de bar nu verschillende dimentiies had bij de verschillende schermgroottes. 

```css
@media (min-width:730px){
    nav.progress {
        ul {
            li {
                .step {
                    $position-top: 16.8rem;
                    $position-left: 8.5rem;
                    $bar-height: 15px;

                    &::before {
                        content: "";
                        position: absolute;
                        top: $position-top;
                        left: $position-left;
                        height: $bar-height;
                        border-radius: 15px;
                        background-color: white;
                        z-index: -10;
                        right: 10rem;
                    }

                    &::after {
                        content: "";
                        position: absolute;
                        left: $position-left;
                        top: $position-top;
                        width: 10%;
                        height: $bar-height;
                        border-radius: 15px;
                        background-color: #00CD8E;
                        z-index: -1;
                    }
                }
            }
        }
    }
```

### Reflection

In week 3 hebben we volgens mij het meeste voortgang geboekt. We hebben de core functionaliteiten van de app zo veel mogelijk afgerond. De form is helemaal werkend en er kunnen planten worden geruild, deze gaan nu ook naar een database. Ymaro was bezig met de hygraph api omzetten naar supabase. Dit was veel moeite maar het was hem uiteindelijk gelukt. Onze applicatie was eigenlijk 100% werkend. We konden nu voornamelijk focussen op het redeiign en bug fixes.

## Week 4

### Redesign 

Deze zijn we begonnen met het laatste resign. We hebben veel feedback gekregen van de design review. We hebben deze feedback gebruikt om de applicatie te verbeteren. We hebben de kleuren aangepast en de layout aangepast. We hebben ook een nieuw logo gemaakt. 

![redesign 3](images/hifischermen3.png)

Dit was het laatste design waar Max aan had gewerkt. Nu was het de bedoeling om dit om te zetten naar code. Ik heb me voornamelijk bezig gehouden met de form en de progressbar. Ik heb de form opnieuw opgezet en de styling aangepast. Ik heb de progressbar ook opnieuw opgezet. Ik heb de stappen in de progressbar veranderd en de styling aangepast.

![form](images/prototype-4-results.png)

Dit is het design waar we het opbaseerde.

```javascript
"use client"

import Styles from "./styles.module.scss";
import { useEffect, useState } from "react";
import Result from "@/components/result";
import NextButton from "@/components/next-button";

export const FotoResults = ({ results, updateStep, setIdentifiedPlant, identifiedPlant }) => {

    const [activePlant, setActivePlant] = useState(identifiedPlant);

    const goToNextStep = () => {
        setIdentifiedPlant(activePlant);
        updateStep((prev) => prev + 1);
    };

    return (
        <>
        <section className={Styles.results}>
            <div className={Styles.heading}>
                <h1>Resultaten</h1>{results && results.length > 1 ? <span>({results && results.length} planten gevonden)</span> : <span>({results && results.length} plant gevonden)</span>}
            </div>
            <p>Hier zijn de resultaten van de planten die het meest overeen komen</p>
            <ul>
                {results && results.map(result => {
                    
                    const isActivePlant = activePlant && activePlant?.gbif?.id === result.gbif.id;
                    return <Result
                        key={result.gbif.id}
                        item={result}
                        setActive={setActivePlant}
                        active={isActivePlant}
                    />
                })}
            </ul>
            {activePlant && activePlant?.gbif?.id && <NextButton clickFunction={goToNextStep} />}
        </section>
        
        </>
    );
};
```




```css
.identifier{
    display: flex;
    flex-direction: column;
    gap: 1rem;

    button {
        padding: 1rem 2rem;
        background-color: #00CD8E;
        border-radius: 2rem;
        font-size: 1.25rem;
        font-weight: bold;
    }
}

section.results{
    margin-top: 35px;

    div.heading{
        display: flex;
        gap: 10px;

        span{
            font-weight: 300;
        }
    }

    p{
        margin-bottom: 30px;
    }
}
```


## Week 5

Tijdens deze week heb ik voornamelijk gefocust op het afronden en het opleveren van onze applicatie.

### Meeting

We hadden ook onze laatste meeting met onze opdrachtgever. We hebben onze applicatie gepresenteerd en zij was heel blij met het uiteindelijke product. Ze heeft veel inspiratie kunnen op doen en gaat zeker verder met ons product. Er zal nog verder gecommuniceerd worden over de toekomst van de applicatie en de overhandiging van het product. 

### Poster

Voor de expo was het wel nice om een poster te hebben de wat meer over het product een flow verteld. Ik heb deze poster gemaakt.

![poster](images/a4.png)

### Design rationele 

Daarnaast heb ik gewerkt aan onze design rationele deze moest samen met de applicatie worden opgeleverd. 

### Product Biografie

Ook heb ik gewerkt aan dit document. Deze moest individueel worden opgeleverd.

### End reflection

In het algemeen, vind ik dat het uiteindelijke product een van het beste producten is die ik heb gemaakt. Ik ben heel blij met het eindresultaat. Ik heb veel geleerd van dit project. Bijvoorbeeld hoe een wat groter project in teamverband werkt en dit samen met een echte opdrachtgever. 

Daarnaast was het werken in een nieuwe framework zeker een leerervaring, omdat ik naast het opleveren van een wekelijks product ook nog eens moest leren hoe ik met het framework moest omgaan.

Ook ben ik blij met onze opdrachtgever. Mariska was heel positief en behulpzaam. Ze gaf ons veel creatieve vrijheid en was altijd bereid om te helpen. Hierdoor konden wij veel experimenteren en hebben we een heel mooi product kunnen opleveren.