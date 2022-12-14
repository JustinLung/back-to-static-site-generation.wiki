Tijdens deze sprint, heb ik de Ilojo Bar website die ik in sprint 14 heb gebouwd, een SSG van gemaakt. Hierbij wordt de data die uit Hygraph wordt gehaald, statisch gegenereerd. Dit kan een aantal voordelen hebben. De site kan sneller geladen worden en een Static Site Generator automatiseert de taak van het coderen van individuele HTML-pagina's en zorgt ervoor dat die pagina's van tevoren gereed zijn om aan gebruikers te worden aangeboden.

## Sveltekit SSG
In de +layout.ts heb ik de code, zodat elke pagina wordt geprerendered:
 
```js
export const prerender = true;
```

## Hygraph
In Hygraph heb ik een command gekregen om als je de content veranderd, dat je dan de site kan builden, zodat die meteen naar Vercel gehost kan worden. Hierdoor hoef je niet in code elke keer je project opnieuw te gaan builden. 

![Hygraph](https://user-images.githubusercontent.com/34651215/207608389-d3af5860-3144-49d9-8e3a-55006e64c1e1.png)

## SSG Resulaten
Hieronder zie je het verschil van de sites. Links zie je het resultaat van de SSG gebouwde website en rechts zie je de SSR gebouwde site. Voor de laadtijd van de website is er een verschil van 100ms. Dus er is toch een groot verschil tussen deze 2 websites.

![SSG-Resultaten](https://user-images.githubusercontent.com/34651215/207606558-f8192d4f-eecc-438d-89b3-eb54a30eaa49.png)


