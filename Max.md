## Week 1

In de eerste week van de meesterproef, na de kickoff, hadden we een eerste meeting op locatie bij Buurtcampus Oost. Hier leerde we onze begeleider Mariska kennen. Ze deelde haar doelen en wensen met ons over PlantSwap, wat erg waardevol was voor ons project.

Met de informatie die we hadden verzameld, gingen we aan de slag met het schrijven van een debriefing. We wilden ervoor zorgen dat we alle belangrijke details van de meeting op een gestructureerde manier vastlegden, zodat we later gemakkelijk konden verwijzen naar de belangrijkste punten. De debriefing was een gezamenlijke inspanning, waarbij we de taken onderling verdeelden om ervoor te zorgen dat alle relevante informatie werd opgenomen. In mijn specifieke taak richtte ik me op het beschrijven van de doelgroep van PlantSwap. Door me te verdiepen in de behoeften en interesses van de buurtbewoners van Amsterdam Oost, kreeg ik een beter begrip van de gebruikers die we wilden bereiken met onze webapplicatie.

Met een duidelijk beeld van de doelgroep gingen we verder met het ontwerpen van de gebruikersinterface. Ik begon met het maken van schetsen om een idee te krijgen van hoe de flow van de webapplicatie eruit zou kunnen zien. Mijn visie was om op de homepagina een overzicht te tonen van alle beschikbare planten, waarbij elke plant werd vergezeld van een plus-knop rechtsboven om een nieuwe plant toe te voegen. Deze knop zou gebruikers doorverwijzen naar een formulier waar ze een foto van de plant konden uploaden en aanvullende informatie konden invullen. Om gebruikers in staat te stellen hun interesse in specifieke planten aan te geven, plande ik knoppen met de tekst "meenemen" op de gedetailleerde pagina's van elke plant. Deze knoppen zouden gebruikers in staat stellen aan te geven of ze geïnteresseerd waren in het ruilen of doneren van die specifieke plant. Op dat moment had ik nog niet volledig nagedacht over hoe we de PlantNet Identifier API zouden integreren, maar dat was iets waar we later aan konden werken.

![](images/schetsmax.jpg)

Na het schetsen van de gebruikersinterface begon ik mijn concept verder uit te werken in wireframes. Met behulp van de ontwerptool Figma kon ik de lay-out en interactie van de webapplicatie verduidelijken. Dit stelde me in staat om mijn ideeën beter te communiceren met mijn teamleden en onze begeleider Mariska. Het was een waardevol hulpmiddel om feedback te verzamelen en eventuele aanpassingen aan te brengen voordat we ons volledig op de ontwikkeling van de webapplicatie zouden storten.

![](images/wireframes.png)

Daarnaast besloot ik om een extra functionaliteit toe te voegen aan de wireframes: een backend-scherm specifiek voor de admins. Ik was ervan overtuigd dat het belangrijk was dat beheerders van PlantSwap een overzicht hadden van alle transacties die plaatsvonden op het platform. Mijn wireframe voor het backend-scherm gaf admins de mogelijkheid om in de gaten te houden welke planten werden meegenomen en toegevoegd. Bovendien zouden ze in staat zijn om eventuele wijzigingen of aanpassingen aan te brengen indien nodig, waardoor ze de controle en het beheer van het platform konden behouden.

![](images/adminwireframe.png)

Aan het einde van de week was het tijd om een belangrijke beslissing te nemen over de technologiestack die we zouden gebruiken voor ons project. Na overweging en overleg binnen het team, kozen we voor Next.js als onze voorkeursoplossing. Hoewel ik zelf nog geen voorkennis had van React, vond ik dit een geweldige kans om te leren en mezelf uit te dagen. Gelukkig hadden andere teamgenoten al ervaring met React en was ik ervan overtuigd dat we als team samen konden werken om deze uitdaging succesvol aan te gaan.

Al met al was de eerste week van ons groepsproject voor PlantSwap een zeer productieve week. We hadden een duidelijke meeting met onze begeleider, maakten een debriefing, creëerden schetsen en wireframes voor de gebruikersinterface en maakten belangrijke beslissingen over de technologiestack.

## Week 2

Mijn eerste taak was het ontwerpen van de eerste HiFi-schermen op basis van de wireframes die ik vorige week had gemaakt. Om de juiste sfeer en boodschap over te brengen, koos ik voor een huisstijl met veel groene kleuren. Dit hielp bij het creëren van een visuele uitstraling die duurzaamheid en natuur uitstraalde. Met de HiFi-schermen kon ik een gedetailleerder beeld geven van hoe de uiteindelijke gebruikersinterface eruitzag, waardoor het voor ons team en onze begeleider Mariska gemakkelijker werd om ons concept te begrijpen.

![](images/hifischermen.png)

In de beginfase van de week had ik besloten om aparte pagina's te maken voor het meenemen en doneren van planten, elk met een eigen formulier. Dit was echter een beslissing die we later in de week als team hebben heroverwogen. Na uitgebreide discussies hebben we besloten om deze twee acties samen te voegen op één pagina. Het nieuwe idee was om gebruikers in staat te stellen met één formulier een plant toe te voegen en deze direct te ruilen. Deze wijziging vereiste enige aanpassingen aan de gebruikersinterface en het formulierontwerp, maar uiteindelijk resulteerde het in een meer gestroomlijnd en intuïtief proces voor de gebruikers van PlantSwap.

Naast deze taken heb ik me ook beziggehouden met het ontwikkelen van de navigatiebalkcomponent in Next.js. Dit was voor mij een nieuwe uitdaging, aangezien ik nog niet veel ervaring had met het werken met components. Ik moest wennen aan het concept en de juiste implementatie vinden. Gelukkig had ik wel al ervaring met SCSS voor de styling, waardoor ik de look en feel van de navigatiebalk kon vormgeven. Een specifieke uitdaging waar ik mee te maken kreeg, was het implementeren van de 'active state' van de navigatie. We wilden dat het icoontje van de pagina waarop de gebruiker zich bevond, een andere kleur had dan de overige icoontjes. Na het raadplegen van verschillende bronnen en het bekijken van youtube video's, vond ik de juiste oplossing en lukte het me om de gewenste functionaliteit te bereiken.

```javascript
<footer className={styles.nav} id="navigation">
  <nav>
    <ul>
      <li className={route === "/" ? styles.active : ""}>
        <Link href="/" id="home-link">
          <Image
            src="/icons/home.svg"
            width={30}
            height={30}
            alt="Afbeelding voor home link"
          />
          <p>Home</p>
        </Link>
      </li>
      <li className={route === "/plants" ? styles.active : ""}>
        <Link href="/plants">
          <Image
            src="/icons/plants.svg"
            width={30}
            height={30}
            alt="Afbeelding voor planten link"
          />
          <p>Planten</p>
        </Link>
      </li>
      <li className={route === "/plants/new" ? styles.active : ""}>
        <Link href="/plants/new">
          <Image
            src="/icons/add.svg"
            width={30}
            height={30}
            alt="Afbeelding voor ruilen en doneren link"
          />
          <p>Swap</p>
        </Link>
      </li>
    </ul>
  </nav>
  <a href="#skip-to-nav" id="skip-to-main">
    <p>Go back to main content</p>
  </a>
</footer>
```

Naast de navigatiebalkcomponent heb ik ook gewerkt aan het ontwikkelen van verschillende formuliercomponenten. Deze componenten waren bedoeld voor het 'multistep'-formulier, waarmee gebruikers een plant kunnen toevoegen en ruilen.

```javascript
			<Label labelFor="naam">
				<span>Naam {!form.naam.trimStart() && ": Invullen is verplicht!" }</span>
				<Input type="name" id="naam" placeholder="Naam" updateForm={updateForm} value={form.naam.trimStart() || ""} required={true}/>
			</Label>

			<Label labelFor="latijnsenaam">
				<span>Latijnse Naam{!form.latijnsenaam.trimStart() && ": Invullen is verplicht!" }</span>
				<Input type="name" id="latijnsenaam" placeholder="Latijnse naam" updateForm={updateForm} value={form.latijnsenaam.trimStart() || ""} required={true}/>
			</Label>

			<Label labelFor="landvanherkomst">
				<span>Land van herkomst</span>
				<Input type="name" id="landvanherkomst" placeholder="Land" updateForm={updateForm} value={form.landvanherkomst || ""} />
			</Label>
```

Al met al was week 2 een drukke maar zeer productieve week voor mij en ons team. Gedurende deze week begon het project steeds meer vorm te krijgen en voelde ik me enthousiast om verder te gaan naar de volgende fase van de ontwikkeling.

## Week 3

Een belangrijk aspect deze week was het verwerken van de feedback die we hadden ontvangen tijdens de design reviews. Op basis van deze feedback hebben we enkele kleine aanpassingen doorgevoerd om het design te verbeteren. Een van deze aanpassingen was het wijzigen van de achtergrondkleur. De oorspronkelijke lichtgroene achtergrond zorgde voor minder duidelijk leesbare tekst, vooral in combinatie met de donkergroene tekstkleur. Om dit probleem op te lossen, hebben we de achtergrondkleur gewijzigd naar wit, waardoor de tekst nu veel beter leesbaar is.

![](images/hifischermen2.png.jpg)

Een groot deel van mijn tijd heb ik besteed aan het werken aan de detailpagina's voor de planten. Om deze pagina's te ontwikkelen, moesten we de juiste data ophalen uit onze Supabase-database, waaronder afbeeldingen, namen, beschrijvingen, enzovoort. Mijn focus lag voornamelijk op het stylen van deze pagina's. Ik heb ervoor gekozen om ze als een volledig scherm weer te geven, met een uitschuifbaar element waar alle informatie over specifieke planten te lezen is. Daarnaast hebben we een knop "Plant ruilen" toegevoegd onderaan de pagina. Wanneer een gebruiker op deze knop klikt, wordt er een parameter met het plant-ID aan de URL toegevoegd. Dit stelt ons in staat om later in het ruilproces automatisch de geselecteerde plant te identificeren.

```javascript
       <PlantDetailsLayout>
            <Suspense fallback={<Loading />}>
                <figure className={Styles.cover}>
                    <div className={Styles.cover_background}></div>
                    {

                        !loading && <Image src={info.fotos[0].url} alt={`Afbeelding voor ${info.naam}`} fill={true} placeholder="/images/cover.svg"/>
                    }
                </figure>
                <article className={Styles.information}>
                    {
                        loading ? <Loading /> : <Information info={info}  />
                    }
                </article>
                <Link className={Styles.swap} href={`/plants/new?id=${id}`}>
                    <button>Plant ruilen</button>
                </Link>
            </Suspense>
            <BackButton />
        </PlantDetailsLayout>
```

Daarnaast heb ik verschillende mini-componenten ontwikkeld die in de hele applicatie kunnen worden gebruikt. Dit omvat onder andere een knop, formulier-velden en labels. Door deze componenten te maken, kunnen we ze eenvoudig importeren en hergebruiken in plaats van ze telkens opnieuw te moeten maken en vorm te geven. Dit bevordert de consistentie en efficiëntie van onze ontwikkeling.

```javascript
export default function Button({ buttonId, label, clickAction, disabled = false}) {
  return (
    <button className={styles.button} id={buttonId} onClick={clickAction} disabled={disabled}>
      {label}
    </button>
  );
}
```

Om ervoor te zorgen dat de applicatie zowel op mobiele apparaten als op desktops goed functioneert, heb ik een eerste desktopversie van het ontwerp gemaakt in Figma. Hoewel de nadruk voornamelijk ligt op het optimaliseren van de mobiele ervaring, is het belangrijk dat de applicatie ook goed werkt op desktops. Het ontwerp van de desktopversie stelt ons in staat om volgende week aan de slag te gaan met het maken van de applicatie responsive, waarbij we de juiste aanpassingen kunnen doen om ervoor te zorgen dat de applicatie goed werkt op verschillende schermformaten.

![](images/desktopscherm.png.jpg)

## Week 4

Na de design reviews en de feedback van Mariska hebben we besloten om nog een laatste upgrade door te voeren in het design van de applicatie. We hebben een nieuw kleurenpalet geïmplementeerd dat een zeer frisse uitstraling geeft. In de eerdere versies van de applicatie was er een overvloed aan groentinten, wat op zich mooi was, maar soms zorgde voor gebrek aan onderscheid tussen bepaalde elementen. Bijvoorbeeld, de navigatiebalk en knoppen hadden dezelfde kleur, wat leidde tot verwarring. Door het toevoegen van het nieuwe kleurenpalet hebben we ervoor gezorgd dat de elementen duidelijker worden onderscheiden en het gebruiksgemak wordt vergroot.

![](images/hifischermen3.png)

Een van mijn belangrijkste taken deze week was het herontwerpen van de homepagina en het toevoegen van meer content. Ik heb een hero-sectie gemaakt met een call-to-action om gebruikers aan te moedigen te beginnen met ruilen. Daarnaast heb ik ook een sectie toegevoegd waarin ik informatie heb verstrekt over PlantSwap, inclusief een Google Maps-locatie waar de stekjeskast zich bevindt. Deze aanvullingen zorgen ervoor dat de homepagina aantrekkelijker en informatiever is voor de gebruikers.

Tijdens het werken aan de swapformulier flow ontvingen we waardevolle feedback van Sanne. Hij merkte op dat het tonen van de geüploade foto eerst zeer klein aan de onderkant van de pagina met de naam en grootte van de afbeelding enige onduidelijkheid veroorzaakte. Naar aanleiding van deze feedback hebben we onmiddellijk wijzigingen aangebracht. Nu wordt de afbeelding groter weergegeven met een knop om door te gaan of opnieuw te beginnen. Dit zorgt voor een verbeterde gebruikerservaring en een duidelijker overzicht van de geüploade foto's.

![](images//fotogeupload.png)

Verder heb ik een error state component ontwikkeld. Deze component bestaat uit een eenvoudige pagina met een illustratie, tekst en een knop om terug te keren. We kunnen deze error state tonen wanneer de PlantNet Identifier API geen match heeft gevonden met de geüploade afbeelding. Dit stelt gebruikers in staat om gemakkelijk terug te keren naar de vorige stap en een andere foto te proberen. Het toevoegen van deze error state-component draagt bij aan het verbeteren van de gebruikerservaring en het bieden van duidelijke feedback in geval van fouten.

```javascript
export default function ErrorState({ retry }) {
    return (
        <div className={Styles.error}>
            <Image src="/icons/error.svg" width={160} height={160} alt="Error state icon" />
            <h2>Oeps, er is iets mis gegaan</h2>
            <p>We kunnen helaas geen planten vinden in onze database.</p>
            <button onClick={retry}>
                Opnieuw proberen
            </button>
        </div>
    );
}
```

## Week 5

In de laatste week van ons groepsproject voor PlantSwap heb ik me gericht op de laatste afwerkingen en documentatie.

Aan het begin van de week heb ik de redesign toegepast op de detailpagina's van de planten. Ik heb de CSS aangepast en enkele extra informatievelden toegevoegd, zoals moeilijkheidsgraad, temperatuur en vereiste hoeveelheid zonlicht voor elke plant. Deze informatie was al verwerkt in het formulier en werd opgeslagen in Hygraph. Hierdoor kon ik eenvoudig de extra informatie ophalen en toevoegen aan de HTML van de detailpagina's. Door deze aanpassingen hebben we ervoor gezorgd dat gebruikers meer gedetailleerde informatie krijgen over elke plant, wat bijdraagt aan een betere gebruikerservaring.

![](images/redesigndetail.png.png)

Vervolgens heb ik me de rest van de week gericht op het maken van de design rationale. In de design rationale leggen we de opdracht, ontwerpkeuzes en de huisstijl van PlantSwap uit. Het was belangrijk dat de design rationale qua vormgeving goed aansloot bij de huisstijl van PlantSwap, dus ik heb ervoor gezorgd dat de vormgeving en stijl consistent waren met de rest van de applicatie. De design rationale is een belangrijk document dat ons denkproces en de beslissingen achter het ontwerp van de applicatie documenteert.

Ten slotte heb ik mijn procesverslag volledig klaargemaakt om in te leveren. Ik moest nog enkele foto's toevoegen en hier en daar wat tekst uitbreiden om een volledig en informatief verslag te hebben.

## Reflectie

Ik vond dit project erg leuk en uitdagend om aan te werken. Het heeft me de mogelijkheid geboden om eindelijk een beetje bekend te raken met React/Next.js, iets wat ik altijd al wilde leren maar steeds uitstelde. Hoewel ik het gevoel heb dat ik op het gebied van development iets minder heb kunnen bijdragen dan mijn teamgenoten, komt dit voornamelijk door het niveauverschil en de ervaring die zij al hadden met React. Desondanks denk ik dat ik op de juiste manier heb kunnen bijdragen aan de kleinere, eenvoudigere taken binnen Next.js. Bovendien heb ik geprobeerd dit te compenseren door meer verantwoordelijkheid te nemen op het gebied van ontwerp en vormgeving.

Tijdens dit project kon ik verschillende vaardigheden toepassen die ik heb geleerd in vakken zoals "Web App from Scratch". Daar maakte ik voor het eerst kennis met het gebruik van import en export in JavaScript, wat goed van pas kwam in Next.js vanwege de vele afzonderlijke componenten. Ook kon ik de vaardigheid om states te maken, zoals de error state, toepassen in dit project.

Daarnaast heb ik tijdens het vak "Browser Technologies" geleerd hoe belangrijk het is om te focussen op de kernfunctionaliteit. In ons project hebben we vanaf het begin duidelijk bepaald wat onze kernfunctionaliteit is, en we hebben ons erop gericht om die eerst volledig te implementeren. Pas daarna zijn we gaan kijken naar eventuele extra functies die we konden toevoegen.

Wat betreft het vak "Human Centered Design", heb ik vooral de methode van het bepalen van de behoeften van de gebruiker toegepast. Dit hebben we gedaan in ons project board op GitHub. Aan het begin van het project hebben we zoveel mogelijk gebruikersbehoeften toegevoegd, waarna we ze een voor een hebben uitgewerkt.