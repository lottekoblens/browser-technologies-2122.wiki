## Week 1

In week 1 moesten we twee opdrachten doen.

### Opdracht 1

In opdracht 1 moesten we gaan onderzoeken wat Progressive enhancement is en daar moesten we een metafoor bij bedenken. Dit hebben we toen uitgewerkt op een webpagina, deze pagina is [hier](https://dannyfrelink.github.io/progressive-enhancement/) te bekijken.

### Opdracht 2

Opdracht 2 is [hier](https://github.com/lottekoblens/browser-technologies-2122/wiki/Opdracht-2:-Breek-het-web) te bekijken. 
In opdracht 2 moesten we kijken hoe een bepaalde website eruit zou zien als je bepaalde functionaliteiten uit zou zetten. Ik heb daarbij afbeeldingen en custom fonts uitgezet.

## Week 2

In week 2 kregen we uitleg over de eindopdracht en moesten we een use case kiezen. Ik heb voor deze gekozen:
_Ik wil een enquête kunnen invullen over de minor Web Development, met verschillende antwoordmogelijkheden. Als ik de enquête niet afkrijg, wil ik later weer verder gaan met waar ik ben gebleven._

Het eerste wat ik toen ging doen was het maken van een wireflow/breakdown schets. Daarbij was het van belang dat ik ging bedenken wat de core functionaliteit is en hoe deze eruit zal zien. 

<img src="https://github.com/lottekoblens/browser-technologies-2122/blob/main/images/wireflow.jpg" width="600">

### HTML

Na het maken van de wireflow ben ik begonnen met de enquête maken met alleen HTML. Zodat de enquête dus zonder JavaScript en zonder CSS ingevuld kan worden. Ik ben hierbij gaan werken met formulieren. Elk vak heeft dan zijn eigen pagina met zijn eigen formulier. Dat ziet er als volgt uit:

<img src="https://github.com/lottekoblens/browser-technologies-2122/blob/main/images/home-html.png" width="300">
<img src="https://github.com/lottekoblens/browser-technologies-2122/blob/main/images/css-html.png" width="300">

Met een beetje CSS toegevoegd, ziet het er als volgt uit: 

<img src="https://github.com/lottekoblens/browser-technologies-2122/blob/main/images/home-css.png" width="300">
<img src="https://github.com/lottekoblens/browser-technologies-2122/blob/main/images/css-css.png" width="300">

### Error message

Ik ben gaan proberen een eigen error message te tonen wanneer de input van het formulier invalid is. Maar ik kreeg toen het probleem dat een veld de melding bleef geven dat de waarde niet goed was (als deze eerst bij een submit fout was), terwijl deze dan wel juist was ingevuld. Dit kon ik niet oplossen. Ik heb het geprobeerd met onderstaande code:

```js

const elements = document.querySelectorAll('input, select, textarea');


elements.forEach(element => element.addEventListener('invalid', function (event) {
    if (event.target.validity.valueMissing) {
        event.target.setCustomValidity('Vul hier de juiste gegevens in!');
    }
}))
```