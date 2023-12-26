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

Ik kreeg hierdoor een error `SyntaxError: Cannot use import statement outside a module`. Ik heb ScrollTrigger een beetje anders geimporteerd door `import { ScrollTrigger } from "gsap/dist/ScrollTrigger";` te gebruiken en nu werkt het wel.

```svelte
<script>
    import { gsap } from "gsap";
    import { ScrollTrigger } from "gsap/dist/ScrollTrigger";

    gsap.registerPlugin(ScrollTrigger);
</script>
```

### ScrollTrigger animatie
Ik teste ScrollTrigger uit door een simpele animatie te proberen die mijn heading 400 pixels beweegt. Hierin is de heading de scrollTrigger, dit betekent dat deze code begint als de trigger (de heading) in de viewport komt.

```svelte
        gsap.to(".heading", {
            scrollTrigger: ".heading",
            x: 500,
        });
````

Ik kreeg toen deze error `TypeError: Cannot read properties of undefined (reading 'querySelectorAll')`. Dit kwam doordat ik in Svelte werk en de GSAP functie opgeroepen wordt voordat er waarden gegeven zijn aan de properties. Ik heb dit gefixt door het in een onMount te zetten.

## Scroll animatie

## Boek animatie

## Knelpunten - Bouwen
- Parallax:
- Scroll animatie:
- Boek animatie:

### Mogelijke oplossingen
- Parallax:
- Scroll animatie:
- Boek animatie:

## Inspiratie - Bouwen
### Parallax:
- https://youtu.be/sLX82OTCZRM?si=Za9tFM7VaFBLdnxt
- https://gsap.com/docs/v3/Plugins/ScrollTrigger/

### Scroll animatie/Layout:
- 

### Boek animatie:
- https://codepen.io/lina994/pen/qBXGvby