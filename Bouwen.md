- [Parallax](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#parallax)
- [Knelpunten - Bouwen](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#knelpunten---bouwen)
- [GSAP](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#gsap)
- [SVG Path](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#svg-path)
- [Inspiratie - Bouwen](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#inspiratie---bouwen)
- [Knelpunten - Toekomst](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#knelpunten---toekomst)

## Parallax
Ik begon door mijn 7 layers op elkaar te positioneren met behulp van [deze](https://youtu.be/sLX82OTCZRM?si=Za9tFM7VaFBLdnxt) tutorial. Dit is gewoon gedaan doormiddel van `position: absolute` waarmee je alle img's op dezelfde plek zet.

![image](https://github.com/kosterm14/i-love-web-app/assets/61830362/a31bc2e8-e207-4062-89d0-4e5bfb4a870a)

Ik kwam erachter dat ik mijn parallax kon maken met behulp van GSAP. Ik had hier al een keer eerder van gehoord omdat Cyd het er soms over heeft. Ik kwam via de GSAP website op [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/).

Note van future Marco:
Ik heb met behulp van GSAP, scrollTrigger en scrub uiteindelijk, zoals hieronder te zien is, mijn parallax afgemaakt. Een uitleg van wat deze woorden betekenen is hieronder te vinden in het kopje GSAP.

![Video zonder titel ‐ Gemaakt met Clipchamp (1)](https://github.com/kosterm14/i-love-web-app/assets/61830362/91750030-454d-48b3-b72c-0b54f26fc506)

Basically wat ik doe is ik maak een tween aan voor elke layer (7 in totaal). Elke layer beweegt van y:0 (het startpunt) naar een y waarde tussen -50 en -250. Omdat alle layers anders bewegen on scroll (door de scrollTrigger) geeft dat een parallax effect.

Ik wou eigenlijk de parallax de andere kant op laten gaan (y+ ipv y-) maar dit zag er door de assets die ik gebruikt heb niet goed uit. Bij een toekomstig project moet ik andere assets zoeken.

## Knelpunten - Bouwen
- Parallax: Ik kwam erachter dat ik GSAP moet gaan gebruiken voor het maken van tweens om mijn parallax te maken. GSAP onder de knie krijgen gaat een moeilijke taak zijn.
- Scroll animatie: Ik ga binnen GSAP veel dingen moeten leren om smooth mijn pagina te animeren on scroll. Dit zijn dingen als scrollTrigger, toggleActions, pinning, snapping, etc. Ook moet ik een manier vinden om de decoratieve lijnen in de achtergrond te tekenen.
- Boek animatie: Ik ben van gedachte veranderd en denk niet meer dat dit idee past bij mijn visie van de website. Ik ga iets nieuws moeten bedenken voor dit deel van de website.

### Mogelijke oplossingen
- Parallax: Ik ga de GSAP docs doornemen en Youtube tutorials kijken om GSAP onder de knie proberen te krijgen en zo het parallax effect te maken.
- Scroll animatie: Er is een 20 min [tutorial video](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) te vinden in de GSAP docs die uitleg geeft over de verschillende opties die ik nodig kan hebben. Ik moet deze bestuderen en leren. Om de lijnen te tekenen kan ik SVG paths gebruiken. Hier ben ik bekend meer door de creative coding deeltaak.
- Boek animatie: Ik wil me meer gaan focussen op het GSAP gedeelte van de website en dit uitbreiden in plaats van een nieuw niet-gerelateerde interactie toevoegen.

## GSAP
- [Installatie](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#installatie)
- [Compatibility problemen (ScrollTrigger en Svelte)](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#compatibility-problemen-scrolltrigger-en-svelte)
- [ScrollTrigger](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#scrolltrigger)
- [ToggleActions](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#toggleactions)
- [Start/End](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#startend)
- [Scrub](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#scrub)
- [Timeline](https://github.com/kosterm14/i-love-web-app/wiki/Bouwen#timeline)

### Installatie
Ik vond [hier](https://gsap.com/docs/v3/Installation/) in de GSAP docs welke stappen ik moest nemen om te installeren wat ik nodig had.
Ik begon door GSAP te installeren in de terminal. 

`npm install gsap`

Ik importeer daarna GSAP en de ScrollTrigger plugin in een <script> tag

`import { gsap } from "gsap";`
    
`import { ScrollTrigger } from "gsap/ScrollTrigger";`

Ten slot register ik de plugin om ervoor te zorgen dat het goed samen werkt met de GSAP core.

`gsap.registerPlugin(ScrollTrigger);`

Ik kreeg hierdoor een error `SyntaxError: Cannot use import statement outside a module`. Ik heb GSAP en ScrollTrigger een beetje anders geimporteerd door "gsap/dist/" te gebruiken in plaats van "gsap/" en nu werkt het wel.

```svelte
<script>
    import { gsap } from "gsap/dist/gsap";
    import { ScrollTrigger } from "gsap/dist/ScrollTrigger";

    gsap.registerPlugin(ScrollTrigger);
</script>
```

### Compatibility problemen (ScrollTrigger en Svelte)
Hoewel het me lukte GSAP te gebruiken is het me nooit gelukt om de ScrollTrigger plugin werkend te krijgen en ik krijg het gevoel dat dit door Svelte komt. Ik ga proberen mijn website te herbouwen in plain HTML, CSS en JS om te kijken of het dan wel werkt.

```js
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.4/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.4/ScrollTrigger.min.js"></script>
```
Installatie is makkelijker voor vanilla html, je hoeft alleen deze twee scripts toe te voegen.

En zoals verwacht werkt het nu wel, het probleem lag dus bij svelte.

### ScrollTrigger
Ik teste ScrollTrigger uit door een simpele tween te proberen die mijn heading 500 pixels beweegt. Hierin is de h2 de scrollTrigger, dit betekent dat deze code begint als de trigger (de h2) in de viewport komt en die h2 dan 500 pixels naar rechts beweegt.

```js
gsap.to(".h2", {
    scrollTrigger: ".h2",
    x: 500,
});
````

Zoals je ziet werkt het nu eindelijk:)

![Video zonder titel ‐ Gemaakt met Clipchamp](https://github.com/kosterm14/i-love-web-app/assets/61830362/38311e08-7788-4e07-9244-22eedffff2e6)

### ToggleActions
Ik kwam erachter dat de bovenstaande scrollTrigger maar 1 keer zou triggeren de eerste keer dat de h2 in de viewport komt. De animatie was dus al voorbij als je terug naar boven scrolde. Je moest dan de hele pagina refreshen. Ik heb de tween hierop aangepast.

```js
gsap.to(".h2", {
    scrollTrigger: {
        trigger: ".h2",
        toggleActions: "restart pause reverse pause",
    },
    x: '40%',
});
```

Ik maak de scrollTrigger een object om zo toggleActions en een startwaarde toe te kunnen voegen. De trigger blijft de h2. Met de toggleActions kun je bepalen wat er met het element gebeurt als het de viewport entered en exit, van bovenaf en onder. 

1. Met de eerste 'restart' waarde geef ik aan dat de animatie (van 40% naar rechts gaan) elke keer moet restarten als ik van bovenaf de h2 in de viewport breng. 
2. Met de tweede 'pause' waarde geef ik aan dat de animatie moet pauzeren als je van bovenaf zo ver scrolt dat de h2 niet meer in de viewport is. Dit pauzeren van animaties die je niet ziet helpt met performance.
3. Met de derde 'reverse' waarde geef ik aan dat als ik van onder scrol naar boven, en de h2 zo mijn viewport binnen komt, dat de animatie moet reversen (naar links dus in dit geval).
4. Met de vierde 'pause' waarde doe ik hetzelfde als met de tweede, alleen van je van onderen naar boven scrolt.

### Start/End
Ik zag ook dat de animatie meteen begon als de h2 in de viewport was. Ik wou echter dat het even zou wachten tot de h2 in het midden van het scherm was.

```js
gsap.to(".h2", {
    scrollTrigger: {
        trigger: ".h2",
        toggleActions: "restart pause reverse pause",
        start: "top center",
    },
    x: '40%',
});
```

Ik heb dit gedaan doormiddel van een 'start'. Start geeft in dit geval aan dat de animatie moet beginnen als de top van de h2 de center van de viewport bereikt. Pas als de h2 in het midden van de page is dus. 

Het einde van de animatie kun je ook zo beïnvloeden met een 'end'. Door bijvoorbeeld `end: "+=800"` te gebruiken geef je aan dat de animatie na 800 pixels moet stoppen

### Scrub
Ik heb mijn parallax hiermee gemaakt door elke layer een andere y waarde te geven en scrub toe te voegen. Hieronder is 1 van de 7 te zien voor voorbeeld purposes.

```js
gsap.to("#l0", {
    scrollTrigger: {
        scrub: true,
    },
    y: -250,
});
```

Scrub zorgt ervoor dat de animatie smooth met de scrollbar mee beweegt in plaats van in 1 keer als de trigger gehit wordt. Zo beweegt de parallax de kant op, en met de snelheid waar je mee scrolt. Je kunt ook bijvoorbeeld 'scrub: 1' gebruiken om de animatie een seconde te delayen van de scrollbar. Dit zorgt voor een cool effect.

### Timeline
Ik heb nu 7 verschillende tweens om mijn parallax te maken. Omdat deze allemaal dezelfde scrollTrigger hebben ga ik dit met een [timeline](https://gsap.com/docs/v3/GSAP/Timeline/) in 1 tween zetten. Dit is ongeveer hetzelfde als een array maken voor herhalende elementen.

Dit is wat ik eerst had. Zoals je ziet is het bijna allemaal hetzelfde.

```js
gsap.to("#l0", {
    scrollTrigger: {
        markers: false,
    },
    y: -250,
});

gsap.to("#l0-2", {
    scrollTrigger: {
        markers: false,
    },
    y: -200,
});

gsap.to("#l1", {
    scrollTrigger: {
        markers: false,
    },
    y: -175,
});

gsap.to("#l2", {
    scrollTrigger: {
        markers: false,
    },
    y: -150,
});

gsap.to("#l3", {
    scrollTrigger: {
        markers: false,
    },
    y: -125,
});

gsap.to("#l4", {
    scrollTrigger: {
        markers: false,
    },
    y: -100,
});

gsap.to("#l5", {
    scrollTrigger: {
        markers: false,
    },
    y: -75,
});

gsap.to("#l6", {
    scrollTrigger: {
        markers: false,
    },
    y: -50,
});
```

Dit is de vernieuwde tween in een tl (timeline)

```js
let tl = gsap.timeline({
    scrollTrigger: {
        markers: false,
    }
});

tl.to("#l0", { y: -250 })
  .to("#l0-2", { y: -200 })
  .to("#l1", { y: -175 })
  .to("#l2", { y: -150 })
  .to("#l3", { y: -125 })
  .to("#l4", { y: -100 })
  .to("#l5", { y: -75 })
  .to("#l6", { y: -50 });
```

Om een of andere reden werkt mijn timeline niet:( Ik ga het dus moeten doen met de oude code.

## SVG Path
Om de lijnen in mijn achtergrond te tekenen vond ik dat SVG paths de perfecte optie zouden zijn. Hier had ik meerdere redenen voor; Allereerst wist ik al goed hoe ik dit moest doen doordat ik ze gebruikt heb in de creative coding deeltaak. Ten tweede zijn ze goed te animeren en tot slot zijn dit soort lijnen precies wat ik nodig heb. Perfect dus!

Ik begon door mijn lijnen te tekenen in de [SVG Path Visualizer](https://svg-path-visualizer.netlify.app/#M200%2C100%20L1500%2C700%0AM100%2C800%20L1500%2C100)

![image](https://github.com/kosterm14/i-love-web-app/assets/61830362/4fa75d43-2c78-4663-8767-2b0036770b6a)

Ik heb ze hierna gemaakt in code

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="-50 -50 1700 2000">
    <path d="M200,100 L1500,700" stroke="var(--color-red1)" stroke-width="50"
        fill="transparent" />

    <path d="M100,800 L1500,100" stroke="var(--color-red2)" stroke-width="50"
        fill="transparent" />
</svg>
```

Ik heb er een tween aan toegevoegd die de stroke-dasharray aanpast on scroll met een scrub van 1.

```js
gsap.to(".line1", {
    scrollTrigger: {
        trigger: ".nldessysimg",
        toggleActions: "restart pause reverse pause",
        start: "top 70%",
        end: "+=800",
        id: "line1",
    },
    attr: {
        "stroke-dasharray": 1000,
        "stroke-dashoffset": 0
    },
});
```
Dit zorgt voor het effect wat je hieronder ziet

![Video zonder titel ‐ Gemaakt met Clipchamp (2)](https://github.com/kosterm14/i-love-web-app/assets/61830362/5a4cfd6c-f837-4c3c-8e2b-7ea647dfa254)

## Inspiratie - Bouwen
### Parallax:
- https://youtu.be/sLX82OTCZRM?si=Za9tFM7VaFBLdnxt
- https://gsap.com/docs/v3/Plugins/ScrollTrigger/
- https://gsap.com/docs/v3/GSAP/Timeline/

### Scroll animatie/Layout:
- https://gsap.com/docs/v3/Plugins/ScrollTrigger/
- https://gsap.com/community/forums/topic/28048-pin-after-animation/
- https://zeroheight.com/help/article/embed-codepen/
- https://scrollmagic.io/docs/animation.GSAP.html
- https://zeroheight.com/help/article/embed-codepen/

### Boek animatie:
- https://codepen.io/lina994/pen/qBXGvby

## Knelpunten - Toekomst
- Responsive: De website is niet reponsive omdat ik me erop wou focussen dat hij af kwam. Het werken met GSAP en het maken van een parallax was allemaal zo nieuw voor me dat ik daar al mijn aandacht aan gaf. Ook was de ontwerpfase erg uitgebreid en tijdrovend.
- Performance: Hetzelfde als het punt hierboven, ik heb, naast het schrijven van 'will-change' om aan te geven wat gaat veranderen op de pagina, geen aandacht besteed aan performance en dit kan ervoor zorgen dat de website wat lag spikes krijgt.
- GSAP: Hoewel ik GSAP nu gebruikt heb en dus een beetje snap, wil ik veel beter worden in GSAP omdat dit naar mijn gevoel belangrijk is. Ook wil ik meer GSAP plugins gebruiken aangezien ik nu alleen nog scrollTrigger gebruikt heb.
- Meer content: Ik heb nu eigenlijk nog maar 1 pagina voor wat ik geleerd heb tijdens de we love web's. Ik wil meer content op de website.

### Mogelijke oplossingen
- Responsive: Als ik ooit nog terug kom bij deze website ga ik @media query's gebruiken om het te laten werken op apparaten van een mobiel formaat.
- Performance: Naast prefers-reduced-motion zou ik niet uit mijn hoofd weten wat ik kan doen voor een betere performance. Ik zou dit, indien ik verder zou werken aan deze website, verder moeten onderzoeken.
- GSAP: Veel oefenen en veel onderzoek doen.
- Meer content: Ik kan, naast de pagina met wat ik tijdens de we love webs geleerd heb, een pagina maken voor dingen die ik in de les geleerd heb. Ook kan ik een pagina maken voor dingen die ik buiten de les in mijn eigen tijd geleerd heb in dit vakgebied.