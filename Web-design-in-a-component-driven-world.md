Waarin je leert over macro and micro layout, container queries en user-preference queries

### Aanpak

Je hebt na de sprint planning variaties geschetst van je component en een hifi ontwerp uitgewerkt. Vandaag gaan we aan de hand van het artikel [The new responsive: Web design in a component-driven world](https://web.dev/articles/new-responsive) onderzoeken wat responsive design betekent voor jouw component en hoe je moderne ontwikkelingen van CSS hiervoor kan gebruiken.

<!-- Voor deze workshop 
Lees het artikel The New Responsive met je tafel.  Bespreek een strategie hoe je de drie onderdelen (responsive to the user, responsive to the container, responsive to the form factor ) kan toepassen op jullie Component Library. 
Schets voor je eigen component een breakdown voor het toepassen van User preference media features en Container queries. Onderzoek hoe het werkt en ….  -->

Responsive web design anno 2025 is een website die zich aanpast aan de vorm van het apparaat, met componenten die zich aanpassen aan de ruimte die beschikbaar is, én waarbij je rekening houdt met gebruikersinstellingen,. 

## Responsive Web Design

Responsive web design is moeilijk. Er bestaan al veel apparaten met verschillende schermen en er komen steeds meer apparaten bij met afwijkende schermformaten. Kleine ronde schermen zoals smart watches, schermen die in- en uitklapbaar zijn (foldables) of die je om je arm kan dragen... wot?

Sinds Ethan Marcotte in 2010 de term Responsive Web Design bedacht, zijn er in CSS steeds meer technieken bij gekomen om rekening te houden met moderne ontwikkelingen. `flexbox`, `grid`, `container queries`, `minmax`, `clamp`, `viewport units` en meer.

Met CSS kan je ook steeds beter rekening houden met gebruikersinstellingen van het apparaat zoals light/dark modes, wel of geen animaties of high contrast. Je kan websites maken die zich aanpassen aan de gebruiker.

<img width="800" alt="" src="https://github.com/user-attachments/assets/89a3d58d-3a22-4e22-b55b-72227e8e97f2" />
 
_Responsive design betekent dat je rekening houdt met de viewpoort, met afwijkende schermen, én met gebruikerinstellingen._


<!-- 
Over media queries, 
Over user preference media features 
Over Container queries
-->

## Responsive to the Form Factor
_Responsive to the Form Factor_ betekent dat een website zich aanpast aan de vorm van een apparaat. Door de uitvinding van flexibele schermen kunnen handhelds gevouwen worden. Bijvoorbeeld Samsung is hiermee bezig. Sommige studenten hebben een smartphone met gevouwen scherm. (Kate?).

<!--
> Flexponsive Design
>
> Evolved responsive strategy that anticipates non-linear screen behaviours such as folding, spanning, stretching beyond 4K, or rotating to portrait mode on oversized touch displays.
>
> [Mastering Responsive Layouts for Foldables and 4K Screens](https://www.zignuts.com/blog/flexponsive-design-for-foldables-and-4k-screens)
-->

<img width="768" alt="" src="https://github.com/user-attachments/assets/e02597ff-22d2-4628-839b-7a43b5d6e753" />

_Design prototype voor de Samsug S Fold_

Om hier layouts voor te maken zijn _Viewport Segments API_ bedacht. Dit is nog in de experimentele fase, nog niet alle moderne browsers ondersteunen dit. Dit komt eraan! https://developer.mozilla.org/en-US/docs/Web/API/Viewport_segments_API/Using
```css
/* Segments are laid out horizontally. */
@media (horizontal-viewport-segments: 2) {
  .wrapper {
    flex-direction: row;
  }

  /* ... */
}

/* Segments are laid out vertically. */
@media (vertical-viewport-segments: 2) {
  .wrapper {
    flex-direction: column;
  }

  /* ... */
}
```

### 👉 Opdracht Foldable screens

Bekijk jullie website in de devtools van Chrome op de _Galaxy Z Fold_ en _Asus Zenbook Fold_. Klopt de layout nog? Wat zou je nog meer kunnen bedenken en maken voor _foldables_?

Bekijk met je team de voorbeeld video voor _foldable screens_ op https://web.dev/articles/new-responsive#responsive_to_the_form_factor

Zoek design inspiratie voor foldable schermen en bewaar voorbeelden in je Figma document. Bijvoorbeeld op Dribbble of Pinterest. 

Maak in jullie Figma een template voor verschillende _fold_ schermen en werk een paar ideeën lo-fi uit. 

Lees met je team de bron [Screen configurations](https://web.dev/learn/design/screen-configurations/) op Web.dev en doe de quiz aan het eind van het artikel: _Test your knowledge of screen configurations_

<!-- 
### 💪 Extra uitdagingen

Onderzoek de _Viewport Segments CSS media features_ en bouw een demo. Hou je werk bij in het issue met _foldable_ design ideeën.
-->

### 🕜 Hoe hiermee verder?
Maak een issue aan met jullie design ideeën, voeg inspiratie toe en bronnen hoe je dit zou kunnen maken. Voeg het label 'could have' toe ...

### Bronnen 
- [Building Web Layouts For Dual-Screen And Foldable Devices](https://www.smashingmagazine.com/2022/03/)
- [Responsive Design / Screen configurations](https://web.dev/learn/design/screen-configurations/)
- [Viewport Segments API](https://developer.mozilla.org/en-US/docs/Web/API/Viewport_segments_API)



## Responsive to the User
Een Media query ‘luistert’ naar de instellingen van de gebruiker, zoals light/dark mode en toegankelijkheid settings.

### User preference media features (Level 5)

In de level 5 _User preference media features_ kan je in CSS rekening houden met verschillende gebruikers instellingen, zoals:  

- prefers-reduced-motion
- prefers-reduced-transparency
- prefers-color-scheme
- prefers-contrast
- forced-colors
- inverted-colors (color media features)
- prefers-reduced-data


<!--
### 👉 Opdracht Mediaqueries level 3,4 en 5
Onderzoek met je tafel welke Media Features van mediaqueries er zijn in Level 3, 4 en 5 van de W3C specs.
-->

### 🛠️  Opdracht: Ontwerp de User preference media features voor jullie opdracht
Ontwerp met je team een component voor verschillende _User preference media features_.

Lees eerst met je team het onderdeel 'Responsive to the user' op https://web.dev/articles/new-responsive#responsive_to_the_user

Dupliceer het ontwerp van een van de componenten in Figma en breidt het ontwerp uit voor 
prefers-reduced-motion, prefers-reduced-transparency, prefers-color-scheme, prefers-contrast/forced-colors 💪, en prefers-reduced-data 💪. Zorg dat je ontwerp voldoet aan de instellingen van de gebruiker ... Gebruik de bijhorende bronnen (hieronder). 

Maak daarna een breakdown en onderzoek hoe je de media feature in CSS goed kan gebruiken. Bedenk met je team hoe je de code PE kan bouwen, en maak code afspraken. Misschien moeten jullie hierna de afspraken en code conventies aanpassen. 

#### Bronnen voor het ontwerpen en bouwen van User preference media feature
- [prefers-reduced-motion: Sometimes less movement is more](https://web.dev/articles/prefers-reduced-motion)
- [prefers-color-scheme: Hello darkness, my old friend](https://web.dev/articles/prefers-color-scheme)
- [Figma variables for light and dark mode — made easy](https://medium.com/@courtneyjordan/figma-variables-for-light-and-dark-mode-made-easy-319c180c449b)
- [I no longer understand prefers-contrast](https://kilianvalkhof.com/2023/css-html/i-no-longer-understand-prefers-contrast/) 💪
- [Creating websites with prefers-reduced-data](https://polypane.app/blog/creating-websites-with-prefers-reduced-data/) 💪


### 🕜 Hoe hiermee verder?
Maak een issue aan zodat je hier later mee verder kan. Documenteer je onderzoek in het issue. 

### Bronnen 
- [Media Queries Level 5 - W3C](https://www.w3.org/TR/mediaqueries-5/)
- [Using media queries - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Using)


## Responsive to the Container

Behalve media queries bestaan er Container queries in CSS. CSS Container Queries (Size) zijn [baseline](https://caniuse.com/css-container-queries) sinds 2023. 

> Container queries are like media queries but different. With media queries, you can adjust CSS based on the viewport width (or height etc.). But with container queries, you can adjust the CSS based on the width of a given container.   

<!-- — [Container Queries in Svelte using Svelte Actions - Jannik Wempe](https://dev.to/jannikwempe/container-queries-in-svelte-using-svelte-actions-33ga) -->
 

Als je voor een component container queries gebruikt kan je de layout laten aanpassen aan de beschikbare ruimte. Als je het component op verschillende plekken in een website gebruikt, past het zich vanzelf aan aan de beschikbare ruimte. Vet ... 

> Many designs have common components that change layout depending on the available width of their container. This may not always relate to the size of the viewport, but instead, relate to where in the layout the component is placed.   
— [CSS Container Queries - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Container_Queries) 

#### Button component
Dit is een mooi voorbeeld van een [button component 'add to cart'](https://codepen.io/miriamsuzanne/pen/RwQmmrw), waarbij het label zich aanpast aan aan de hoeveelheid ruimte:

<img width="700" alt="image" src="https://github.com/user-attachments/assets/4d00baf0-bfba-4bd0-b78b-fc1e51705f8e" />



#### Card Component
Met containers queries kan je dus dezelfde HTML anders tonen als er meer of minder ruimte beschikbaar is. 
Bijvoorbeeld dit [planten _card_ component](https://codepen.io/una/pen/mdOgyVL) heeft dezelfde HTML markup, maar afhankelijk van waar de _card_ wordt gebruikt in de website ziet het component er anders uit:

<img width="700" alt="image" src="https://github.com/user-attachments/assets/6694ea3a-031f-41af-93eb-5fea48116d77" />

```html
  <div class="product">
    <div class="product-container">
      <figure><img src="https://www.ikea.com/us/en/images/products/fejka-artificial-potted-plant-indoor-outdoor-monstera__0614197_PE686822_S5.JPG?f=xs" />
      </figure>
      <div>
        <h3>Monstera</h3>
        <span class="price">$32.99</span>
        <p>This plant is a very good one. There is a product description that talks about plant care and other details here.
        </p>
        <button>Add to Cart</button>
      </div>
    </div>
  </div>
```


### 🛠️ Opdracht: Component in detail ontwerpen en bouwen met container queries voor jullie opdracht

Bekijk met je team de voorbeeld video met de planten in het onderdeel 'Responsive to the container' op https://web.dev/articles/new-responsive#responsive_to_the_container

Werk je eigen component in detail uit in Figma. Hou er rekening mee dat het component op verschillende plekken in de website gebruikt kan worden. 

Maak een breakdown met breakpoints, onderzoek en noteer hoe je het component met container queries kan bouwen. 

<!--
- Component responsive uitwerken op basis van het artikel (voorbeeld Ina menu dinges) 
  - color scheme dark mode/light mode/high contrast, nog een?
  - states, focus, hover, active?

- Breakpoints bepalen (button voorbeeld)

- Breakdown: Lagen toevoegen voor the new responsive/user prefs, ...???
  - code voorbeelden onderzoeken, uitproberen en opnemen in de breakdown, onderzoek opnemen in issues? 
-->


### 🕜 Hoe hiermee verder?
Maak een bijpassend issue, verzamel je schetsen en onderzoek. 

### Bronnen
- [Responsive Icon Demo - Miriam Suzanne](https://codepen.io/miriamsuzanne/pen/RwQmmrw)
- [Responsive Component Demo — Una Kravets](https://codepen.io/una/pen/mdOgyVL)
- [CSS 2025 Container queries and style queries in real projects](https://medium.com/@vyakymenko/css-2025-container-queries-and-style-queries-in-real-projects-c38af5a13aa2)
<!-- - [An Interactive Guide to CSS Container Queries](https://ishadeed.com/article/css-container-query-guide/) -->
<!-- - [A Friendly Introduction to Container Queries - Josh Comeau](https://www.joshwcomeau.com/css/container-queries-introduction/) -->
<!-- - [Container Queries Unleashed - Josh Comeau](https://www.joshwcomeau.com/css/container-queries-unleashed/) -->



## ✒️ Leervragen

Noteer per onderdeel van het artikel [The new responsive: Web design in a component-driven world](https://web.dev/articles/new-responsive) minimaal 1 ding dat je nog niet kent, zoek een bron en maak aantekeningen in je learning journal zodat je het (later) kan onderzoeken.
