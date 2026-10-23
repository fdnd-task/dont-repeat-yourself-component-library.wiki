# Don't Repeat Yourself

## Code & Design review - Component

Jullie zijn voor de website van de opdrachtgever een component design system aan het ontwerpen en maken. 
Een component design system zorgt voor herbruikbaarheid, consistentie en schaalbaarheid binnen projecten.

Deze sprint ben je begonnen met het ontwerpen en bouwen van het eerste component. 

### Aanpak

We beginnen vandaag met het bepalen welke CSS global is, en dus als los CSS bestand in je ```#lib``` thuis hoort, en welke CSS local is voor jouw componenten. Daarna ga je in een groepje van 3 naar elkaars component kijken. Julie bekijken ook de globale component library van een ander team en geven feedback op de structuur. Als je klaar bent en feedback hebt gekregen dan kan je deze verwerken of verder gaan met een volgend component.

### Global CSS vs Component CSS

Met Svelte kun je styling component based doen, daardoor is de CSS alleen van toepassing op de elementen in dat bestand. Je hebt ook de global CSS, daar stop je meestal je custom variables en typografie styling in en misschien meer?

**🛠️ Opdracht **

Doe dit met je team. 

1. Doe eens een search of vraag een LLM wat thuis hoort in de global CSS, schrijf dit op het bord.
2. Loop met je team door de componenten, bekijk welke styling daar naar de global css verhuist kan worden.

### User preference media features

Jullie presenteren om de beurt het ontwerp en de code en geven elkaar feedback: 

1. Presenteer aan de hand van het issue dat je woensdag hebt gemaakt je ontwerp voor prefers-reduced-motion, prefers-contrast, prefers-color-scheme en inverted-colors.
2. Laat je Figma ontwerp zien met de variaties en breakdown
3. Bespreek de code voor de _User preference media features_ en test het in de browser. Schrijf tips en tops in het issue. 

### Container queries (en meer)

Maak een groepje van 3 met studenten, elk uit een ander team. Ga dit keer samenwerken met studenten waar je niet vaak mee samenwerkt, daar leer je van ...

Bespreek eerst hoe je verschillende _User preference media features_ hebt ontworpen en in code gemaakt en laat daarna zien hoe je de container queries hebt toegepast.

Laat om de beurt je ontwerp en de code zien voor het responsive ontwerp dat je hebt gemaakt met container queries. 

1. Presenteer aan de hand van het issue het repsonsive ontwerp van je component. 
2. Laat het ontwerp in Figma zien, met de breakdownschets en breakpoints.
3. Bespreek (en test) de container queries en code van het component. Schrijf feedback in het issue.

### Component library

Bekijk met hetzelfde drietal de indeling van de component library van een ander projectteam (dus niet van een van de leden aan tafel). Vind je de indeling logisch? Is Atomic Design aangehouden? Wat kan er beter? Geef jouw commentaar in de vorm van issues die je inschiet op de repository van het andere team.

## Hoe nu verder?
Verwerk de feedback die je hebt gekregen in issues. Check in hoeverre de feedback overeenkomt met de [FDND Agency conventions](https://docs.fdnd.nl/conventies.html).

Als je de feedback hebt verwerkt voor het eerste component, kun je verder werken aan het volgende component. Je werkt met je team aan een component library voor de opdrachtgever met meerdere waardevolle componenten.

## 👩🏽‍💻 Zelfstudieopdracht: Code Conventions, The New Responsive
Pas aan de hand van de FDND Agency conventions voor [The New Responsive](https://docs.fdnd.nl/conventies.html#the-new-responsive) je bevindingen uit deze workshop toe in de leertaak. Met ander woorden; zorg ervoor dat jou code voldoet aan deze conventions. Hiermee werk je aan de **R** van **RAPPE** componenten.

**Aanpak**
Kies een complex component (bijvoorbeeld een __filter__ of __carrousel__ uit jouw opdracht voor de opdrachtgever en maak deze, tot in de kleinste details responsive. 

🚨 Let op; dit is een zeer uitgebreide opdracht waar je buiten de lesuren mee bezig bent!