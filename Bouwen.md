## Parallax
Ik begon door mijn 7 layers op elkaar te positioneren met behulp van [deze](https://youtu.be/sLX82OTCZRM?si=Za9tFM7VaFBLdnxt) tutorial. Dit is gewoon gedaan doormiddel van `position: absolute` waarmee je alle img's op dezelfde plek zet.

![image](https://github.com/kosterm14/i-love-web-app/assets/61830362/a31bc2e8-e207-4062-89d0-4e5bfb4a870a)

Ik kwam erachter dat ik mijn parallax kon maken met behulp van GSAP. Ik had hier al een keer eerder van gehoord omdat Cyd het er soms over heeft. Ik kwam via de GSAP website op [ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/).

## GSAP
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

### ScrollTrigger animatie
Ik teste ScrollTrigger uit door een simpele tween te proberen die mijn heading 500 pixels beweegt. Hierin is de h2 de scrollTrigger, dit betekent dat deze code begint als de trigger (de h2) in de viewport komt en die h2 dan 500 pixels naar rechts beweegt.

```js
gsap.to(".h2", {
    scrollTrigger: ".h2",
    x: 500,
});
````

Zoals je ziet werkt het nu eindelijk:)

![Video zonder titel ‐ Gemaakt met Clipchamp](https://github.com/kosterm14/i-love-web-app/assets/61830362/38311e08-7788-4e07-9244-22eedffff2e6)

## Knelpunten - Bouwen
- Parallax: Ik kwam erachter dat ik GSAP moet gaan gebruiken voor het maken van tweens om mijn parallax te maken. GSAP onder de knie krijgen gaat een moeilijke taak zijn.
- Scroll animatie: Ik ga binnen GSAP veel dingen moeten leren om smooth mijn pagina te animeren on scroll. Dit zijn dingen als scrollTrigger, toggleActions, pinning, snapping, etc.
- Boek animatie: Ik ben van gedachte veranderd en denk niet meer dat dit idee past bij mijn visie van de website. Ik ga iets nieuws moeten bedenken voor dit deel van de website.

### Mogelijke oplossingen
- Parallax: Ik ga de GSAP docs doornemen en Youtube tutorials kijken om GSAP onder de knie proberen te krijgen en zo het parallax effect te maken.
- Scroll animatie: Er is een 20 min [tutorial video](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) te vinden in de GSAP docs die uitleg geeft over de verschillende opties die ik nodig kan hebben. Ik moet deze bestuderen en leren.
- Boek animatie: Ik wil me meer gaan focussen op het GSAP gedeelte van de website en dit uitbreiden in plaats van een nieuw niet-gerelateerde interactie toevoegen.

## Inspiratie - Bouwen
### Parallax:
- https://youtu.be/sLX82OTCZRM?si=Za9tFM7VaFBLdnxt
- https://gsap.com/docs/v3/Plugins/ScrollTrigger/

### Scroll animatie/Layout:
- https://gsap.com/docs/v3/Plugins/ScrollTrigger/

### Boek animatie:
- https://codepen.io/lina994/pen/qBXGvby