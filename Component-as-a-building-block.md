# Don't Repeat Yourself - Component Library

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

<!--

# Don't Repeat Yourself

## Design Systems & Naamgeving

Over het structureren van componenten met een design system en het consistent benoemen van CSS met BEM en ITCSS.

### Aanpak

Je hebt inmiddels een aantal componenten gebouwd in SvelteKit. Maar hoe zorg je ervoor dat je codebase overzichtelijk blijft als het project groeit? Vandaag leer je twee dingen:

1. Hoe je componenten structureert met een **design system**
2. Hoe je CSS consistent **benoemt en organiseert**

We doen dit in een divergeer–convergeer aanpak: eerst verkennen, dan kiezen.

---

### 1. Design systems: divergeren

Er zijn verschillende manieren om componenten in te delen. Elk systeem heeft zijn eigen logica en past beter bij bepaalde projecten.

**🛠️ Opdracht 1 (20 min)**

Doe deze oefening in tweetallen.

1. Zoek online naar manieren om componenten te structureren. Denk aan:
   - Atomic Design
   - Feature-based structuur
   - Layer-based structuur (bijv. `ui/`, `layout/`, `pages/`)
   - Component-driven development (CDD)
2. Schrijf per methode op het whiteboard:
   - Wat is het idee achter de methode?
   - Hoe ziet de mappenstructuur eruit?
   - Voor welk type project is het geschikt?
3. Presenteer kort aan de groep wat je hebt gevonden.

---

### 2. Design systems: convergeren naar Atomic Design

Na het verkennen gaan we kiezen. Voor dit project werken we met **Atomic Design**, ontwikkeld door Brad Frost.

Atomic Design deelt componenten in op abstractieniveau, van klein naar groot:

| Niveau | Wat is het | Voorbeelden |
|---|---|---|
| **Atoms** | Kleinste bouwstenen, volledig generiek | `Button`, `Input`, `Badge`, `Icon` |
| **Molecules** | Combinaties van atoms | `SearchBar`, `FormField`, `NavItem` |
| **Organisms** | Complexe blokken met context | `Navbar`, `LoginForm`, `ProductCard` |
| **Templates** | Pagina-layouts met slots, geen echte data | `DashboardLayout`, `AuthLayout` |
| **Pages** | In SvelteKit: je `+page.svelte` bestanden | — |

De mappenstructuur in SvelteKit ziet er zo uit:

```
src/lib/components/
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
  templates/
    DefaultLayout.svelte
```

**🛠️ Opdracht 2 (20 min)**

1. Bekijk de componenten die je al hebt in je project.
2. Maak een lijst: welke component is een atom, molecule of organism?
3. Herstructureer je `components/` map naar de Atomic Design indeling.
4. Bespreek met een medestudent: waar twijfel je? Is een component een molecule of een organism?

---

### 3. Naamgeving: divergeren

Naast structuur is ook de naamgeving van je CSS-klassen belangrijk. Zonder afspraken krijg je al snel namen als `.red-button`, `.button2` of `.nav-thing`. Er zijn verschillende methodes om dit te voorkomen.

**🛠️ Opdracht 3 (20 min)**

Doe deze oefening in tweetallen (andere koppels dan opdracht 1).

1. Zoek online naar CSS-naamgevingsconventies. Denk aan:
   - **BEM** (Block Element Modifier)
   - **ITCSS** (Inverted Triangle CSS)
   - **SMACSS** (Scalable and Modular Architecture for CSS)
   - **OOCSS** (Object Oriented CSS)
   - **Utility-first** (zoals Tailwind)
2. Schrijf per methode op het whiteboard:
   - Wat is het basisprincipe?
   - Hoe zien klassenamen eruit?
   - Wat is een voor- en nadeel?
3. Presenteer kort aan de groep wat je hebt gevonden.

---

### 4. Naamgeving: convergeren naar BEM + ITCSS

We combineren twee methodes die goed samenwerken: **BEM** voor de naamgeving van klassen, **ITCSS** voor de organisatie van je CSS-bestanden.

#### BEM — Block Element Modifier

BEM beschrijft de relatie tussen een component en zijn onderdelen:

```css
/* Block */
.card { }

/* Element (onderdeel van het block) */
.card__title { }
.card__image { }

/* Modifier (variant van het block of element) */
.card--featured { }
.card__title--large { }
```

Vuistregels:
- Gebruik `__` voor elementen binnen een block
- Gebruik `--` voor varianten (modifiers)
- Nest geen BEM-klassen in elkaar in je CSS

#### ITCSS — Inverted Triangle CSS

ITCSS organiseert je CSS van generiek naar specifiek, in lagen:

| Laag | Wat staat erin |
|---|---|
| `settings` | Variabelen, tokens (kleuren, fonts, spacing) |
| `tools` | Mixins en functies |
| `generic` | Reset, normalize |
| `elements` | Basis HTML-elementen (`h1`, `a`, `p`) |
| `objects` | Lay-outpatronen zonder visuele stijl |
| `components` | Je BEM-componenten |
| `utilities` | Helper-klassen (`.u-hidden`, `.u-sr-only`) |

In SvelteKit kun je dit combineren met je Atomic Design structuur:

```
src/
  lib/
    styles/
      settings.css    ← custom properties / tokens
      generic.css     ← reset
      elements.css    ← basis HTML stijlen
      utilities.css   ← helper klassen
  components/
    atoms/
    molecules/
    organisms/
```

Componentspecifieke stijlen leven in de `.svelte` bestanden zelf via `<style>`, met BEM-klassenamen.

**🛠️ Opdracht 4 (30 min)**

1. Maak de ITCSS-lagenstructuur aan in je project (`settings.css`, `generic.css`, etc.).
2. Kies één bestaand component en hernoem de CSS-klassen naar BEM-syntax.
3. Verplaats globale stijlen (kleuren, reset, typografie) naar de juiste ITCSS-laag.
4. Bespreek met een docent: klopt de indeling? Staat alles op de juiste plek?

---

#### Extra bronnen

- [Atomic Design — Brad Frost](https://bradfrost.com/blog/post/atomic-web-design/)
- [BEM — officiële documentatie](https://getbem.com/)
- [ITCSS — uitleg door Harry Roberts](https://www.xfive.co/blog/itcss-scalable-maintainable-css-architecture/)
- [SMACSS — officiële documentatie](https://smacss.com/)
- [CSS architectuur vergelijking](https://css-tricks.com/methods-organize-css/)

---

### 💪 Extra uitdagingen

- Maak een `CONTRIBUTING.md` met de afspraken over naamgeving en componentstructuur voor je team
- Zet je atoms en molecules op in [Storybook](https://storybook.js.org/) zodat je een eigen component library krijgt
- Schrijf een barrel file (`index.js`) per Atomic Design-laag zodat imports overzichtelijk blijven

---

### ✒️ Leervragen

Zet de antwoorden in je learning journal:

1. Wat is het verschil tussen een atom, molecule en organism? Geef een voorbeeld uit je eigen project.
2. Waarom is consistente naamgeving belangrijk in een team?
3. Hoe helpt ITCSS om CSS overzichtelijk te houden naarmate een project groeit?
4. Waar liep je tegenaan bij het herstructureren van je componenten, en hoe heb je dat opgelost?
-->