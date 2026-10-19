# Don't Repeat Yourself

## Component as a building block

Over het structureren van componenten met een design system en een standaard in naamgeving.

### Aanpak

Je hebt inmiddels een aantal componenten gebouwd (of aangepast) in je project. Maar hoe zorg je ervoor dat je codebase overzichtelijk blijft als het project groeit? Vandaag leer je twee dingen:

1. Hoe je componenten structureert met een **design system**
2. Hoe je naamgeving consistent gebruikt in verschillende talen

---

### 1. Design systems

Er zijn verschillende manieren om componenten in te delen. Elk systeem heeft zijn eigen logica en past beter bij bepaalde projecten.

**🛠️ Opdracht 1**

Doe deze oefening met je tafel.

1. Zoek online naar manieren om componenten te structureren. 
<!-- Denk aan:
   - Atomic Design
   - Feature-based structuur
   - Layer-based structuur (bijv. `ui/`, `layout/`, `pages/`)
   - Component-driven development (CDD)
-->
2. Schrijf per methode op het whiteboard:
   - Wat is het idee achter de methode?
   - Hoe ziet de mappenstructuur eruit?
   - Voor welk type project is het geschikt?
3. Presenteer kort aan een andere tafel wat je hebt gevonden.

### 2. Atomic design
<!-- Presentatie vooraf -->
Bij FDND hebben we gekozen om het design system van Atomic design in te zetten. 

Atomic Design deelt componenten in op abstractieniveau, van klein naar groot:

| Niveau | Wat is het | Voorbeelden |
|---|---|---|
| **Atoms** | Kleinste bouwstenen, volledig generiek | `Button.svelte`, `Input.svelte`, `Badge.svelte`, `Icon.svelte` |
| **Molecules** | Combinaties van atoms | `SearchBar.svelte`, `FormField.svelte`, `NavItem.svelte` |
| **Organisms** | Complexe blokken met context | `Navbar.svelte`, `LoginForm.svelte`, `Card.svelte` |
| **Templates** | Pagina-layouts | `+layout.svelte`, `+layout.server.js` |
| **Pages** | In SvelteKit: je pagina bestanden | `+page.svelte`, `+page.server.js` |

De mappenstructuur in SvelteKit ziet er bijv. zo uit:

```svelte
src/lib/
  atoms/
    Button.svelte
    Input.svelte
    Badge.svelte
  molecules/
    FormField.svelte
    SearchBar.svelte
  organisms/
    Navbar.svelte
    LoginForm.svelte

src/routes
   +layout.svelte
   +page.svelte

src/routes/blog
   +layout.svelte

src/routes/blog/[slug]
   +page.svelte
```

**🛠️ Opdracht 2**

Doe deze oefening met je team.

1. Bekijk de componenten die er al zijn in het project, ook bestaande projecten kun je valideren.
2. Maak een lijst: welk component is een atom, molecule of organism?
3. Herstructureer je `components/` map naar de Atomic Design indeling. Schrijf deze op het whiteboard
4. Schrijf bij componenten waar je over twijfelt een `?`, bespreek met een ander team wat zij denken van jouw `?`'s
3. Update je `CONTRIBUTING.md` met de conventie van Atomic Design
<!--
### 3. Naamgeving

Naast structuur is ook de naamgeving van je CSS-klassen belangrijk. Zonder afspraken krijg je al snel namen als `.red-button`, `.button2` of `.nav-iets`. Er zijn verschillende methodes om dit te voorkomen.

**🛠️ Opdracht 3**

Doe deze oefening in je team.

1. Zoek online naar CSS-naamgevingsconventies. 
---
Denk aan:
   - **BEM** (Block Element Modifier)
   - **ITCSS** (Inverted Triangle CSS)
   - **SMACSS** (Scalable and Modular Architecture for CSS)
   - **OOCSS** (Object Oriented CSS)
   - **Utility-first** (zoals Tailwind)
---
2. Schrijf per methode op het whiteboard:
   - Wat is het basisprincipe?
   - Hoe zien clasnames eruit?
   - Wat is een voor- en nadeel?
3. Presenteer kort aan een ander team wat je hebt gevonden.
-->
<!--
### 4. Global CSS vs Component CSS

Met Svelte kun je styling component based doen, daardoor is de CSS alleen van toepassing op de elementen in dat bestand. Je hebt ook de global CSS, daar stop je meestal je custom variables en typografie styling in en misschien meer?

**🛠️ Opdracht 4**

Doe dit met je team. 

1. Doe eens een search of vraag een LLM wat thuis hoort in de global CSS, schrijf dit op het bord.
2. Loop met je team door de componenten, bekijk welke styling daar naar de global css verhuist kan worden.
-->

#### Extra bronnen

- [Atomic Design — Brad Frost](https://bradfrost.com/blog/post/atomic-web-design/)
- [BEM — officiële documentatie](https://bem.info/en/methodology/naming-convention/)
- [CSS architectuur vergelijking](https://css-tricks.com/methods-organize-css/)
- [Modern CSS architecture guide](https://brandclickx.com/modern-css-architecture-guide/)
- [Modular scale + vertical space - Carmen Ansio](https://dev.to/carmenansio/creating-a-modular-typography-scale-with-css-2d29)
- [Using Modular Scale to Achieve Consistent Design - Joy Heron](https://joyheron.com/2020-modular-scale-migration)
- [Modular scale + music - Heydon Pickering & Andy Bell](https://every-layout.dev/rudiments/modular-scale/)


### 💪 Extra uitdagingen

- Zet je atoms en molecules op in [Storybook](https://storybook.js.org/) zodat je een eigen component library krijgt
- Schrijf een barrel file (`index.js`) per Atomic Design-laag zodat imports overzichtelijk blijven

### ✒️ Leervragen

Zet de antwoorden in je learning journal:

1. Wat is het verschil tussen een atom, molecule en organism? Geef een voorbeeld uit je eigen project.
2. Waarom is consistente naamgeving belangrijk in een team?
3. Hoe helpt BEM om CSS overzichtelijk te houden naarmate een project groeit?
4. Waar liep je tegenaan bij het herstructureren van je componenten, en hoe heb je dat opgelost?

<!-- 
Old.
## Component as a Building Block

Ontwerp en ontwikkel een component voor jouw component library.

## Aanpak
Het ontwikkelen van een component voor een component library zorgt voor herbruikbaarheid, consistentie en schaalbaarheid binnen projecten. Het maakt samenwerking tussen teams eenvoudiger, versnelt de ontwikkeling en verbetert de onderhoudbaarheid van de code.

N.B.: Zorg er voor dat stap 1 t/m 6 voor woensdag zijn afgerond. Tijdens de les over *the new responsive* wordt aandacht gegeven aan container queries, het is belangrijk dat je de ontwerpfase dan afgerond hebt!

1. Beschrijf tekstueel de functie en eigenschappen die het component heeft. Het is handig als je met iemand uit je team overlegt om te bepalen of het idee wat je hebt bij het component volledig is. Meestal plaats je deze tekst in de issue of sub-issue.
2. Maak (op papier!) een morphologische kaart om variatie in de uitwerking van het component te onderzoeken. Elke functie kan immers op veel verschillende manieren uitgewerkt worden en een goed onderbouwde keuze heeft minstens een aantal alternatieven onderzocht.
3. Onderweg zoek je inspiratie op het web, kijk naar hoe anderen bepaalde dingen hebben aangepakt. Bewaar de door jou gevonden inspiratie door screenshots in Figma bij elkaar te plaatsen. [divergeren]
3. Gebruik jouw morphologische kaart om vijf variaties te genereren. Werk deze variaties grof uit in Figma door een LoFi wireframe te ‘schetsen’. [divergeren]
4. Beargumenteer welke variatie of combinatie van eigenschappen van variaties je uiteindelijk kiest. [convergeren]
5. Maak een HiFi wireframe van de door jou gekozen variatie. Zorg ervoor dat je weet hoe jouw component er uit ziet op verschillende schermgroottes, maak een *responsive design*. [convergeren]
6. Implementeer jouw component in SvelteKit. Begin met het neerzetten van een semantische HTML structuur met dummy-content. Werk *mobile-first* aan de CSS en gebruik hierbij container queries voor *responsivity*, vanzelfsprekend werk je *progressive enhanced*. Dit houdt in dat de pagina waarop je dit component gebruikt bepaalt hoeveel breedte er is. Het kan helpen om een kale test-route met een `+page.svelte` te maken waarin je jouw component meerdere keren met verschillende ruimte aanroept. Op die manier zie je de verschillende verschijningsvormen van jouw component terwijl je aan de CSS werkt.
7. Test jouw component lokaal doorlopend. Responsiviteit is eenvoudig, want je werkt met container queries. Test op [*accessibility*](https://github.com/fdnd-task/wcag-audit/blob/main/docs/INSTRUCTIONS.md) en [*performance*](https://github.com/fdnd-task/performance-audit/blob/main/docs/INSTRUCTIONS.md). Je hoeft in deze fase nog geen device- of user test uit te voeren.
8. Als je lokaal tevreden bent voer je een pull-request uit naar de `dev`-branch om jouw component te integreren met de code-base. Na controle door een teamlid kan jouw component gemerged worden.
9. Test na publicatie remote door de URL naar jouw netlify pagina te openen in de browser. Remote testen levert een ander inzicht dan lokaal omdat jouw component nu in relatie met andere paginaonderdelen ingeladen wordt. Voer opnieuw tests uit voor *accessibility* en *performance*. Probeer ook de URL op verschillende mobiele devices te openen, doe een grondige devicetest.
10. Als meerdere componenten uit jouw team geïntegreerd zijn, plan je [een user test](https://github.com/fdnd-task/fix-the-flow-interactive-website/blob/main/docs/code-design-review-user-testing.md#user-testing) om de werking van jullie systeem te testen. Een user test heeft een plan (wat wil je testen) en wordt uitgevoerd op personen die i) niet in jouw ontwikkelteam zitten en ii) geen frontender zijn.

## Bronnen

- [Morphological Chart uit de Delft Design Guide @ Cornell.edu](https://arl.human.cornell.edu/PAGES_Delft/Morpholigical_Chart-deeper.pdf)
- [Learn how to Brainstorm Ideas with a Morphological Chart @ YouTube](https://www.youtube.com/watch?v=ZsT2F1eTpMM)
-->


