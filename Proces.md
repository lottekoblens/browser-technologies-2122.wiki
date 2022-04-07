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

## Week 3

In deze week ben ik de enquête gaan testen op een Revolution telefoon. Hierbij werkte hetgeen wat ik had over het algemeen prima. Alleen de javascript waarmee ik de gebruiker de optie geef om hun antwoorden te wijzigen werkt niet. Daar ben ik toen verder naar gaan kijken. 

Ook kwam ik erachter dat ```input[type="date"]``` niet op elke browser wordt ondersteund. Toen ben ik gaan kijken wat er dan gebeurt als het niet wordt ondersteund. De input verandert dan naar een input[type="text"]. De gebruiker kan dus nog steeds de datum invullen!

Verder ben ik deze week tot veel inzichten gekomen, die zijn [hier](https://github.com/lottekoblens/browser-technologies-2122/wiki/Inzichten) terug te lezen.

De CSS is gaandeweg ook nog een beetje verandert. De radiobuttons heb ik gepersonaliseerd en een mooiere styling gegeven.

<img src="https://github.com/lottekoblens/browser-technologies-2122/blob/main/images/css-better.png" width="300">