## @supports of @supports not

Met @supports kan je in CSS controleren of een browser bepaalde dingen in CSS ondersteunt. Zo kan je kijken of bijvoorbeeld :focus ondersteunt wordt:

```css
@supports selector(:focus) {

    input[type="text"]:focus,
    input[type="date"]:focus,
    textarea:focus {
        background-color: rgb(211, 184, 230);
    }
}
```

Hiermee zeg je dus dat de code die in de @supports staat alleen uitgevoerd moet worden als de browser het ook daadwerkelijk ondersteunt.

## input[type="date"]

input[type="date"] wordt niet op elke browser ondersteunt. Dus ben ik gaan kijken wat er dan gebeurt als het niet wordt ondersteund. De input verandert dan naar een input[type="text"]. De gebruiker kan dus nog steeds de datum invullen!

## Feature detection JavaScript

Ik begreep niet hoe feature detection werkte in JavaScript, dus heb ik daar extra uitleg over gevraagd. Ik kreeg toen de volgende website als voorbeeld: [W3 Schools](https://www.w3schools.com/html/html5_geolocation.asp). Waar het in het voorbeeld dus op neer komt, is dat er wordt gekeken of de browser een geolocation kan teruggeven. Als de browser dat ondersteunt, dan wordt de code uitgevoerd. Als de browser het niet ondersteunt, wordt er aangegeven dat de browser het niet ondersteunt. Zelf heb ik het op de volgende manier toegevoegd:

```js
if (document.body.classList) {
    AnswersSelect.classList.add('show'); //only show the select when javascript works
} else {
    AnswersSelect.style.display = 'block';
}
```

## Required

Required wordt niet in elke browser ondersteund. Dus daar moest een alternatief voor bedacht worden. Toen kwam ik tot de conclusie dat dat met JavaScript gedaan kan worden. In JavaScript kan je controleren of een input veld is ingevuld of niet. Als het veld niet is ingevuld dan kan je bijvoorbeeld een alert geven dat niet alle velden zijn ingevuld.

```js
const inputs = document.querySelectorAll('input')
const textareas = document.querySelectorAll('textarea')
const form = document.querySelector('form')

const checkInputs = () => {
    form.addEventListener('submit', (event) => {
        inputs.forEach(input => {
            if (input.value.length == 0) {
                event.preventDefault()
                alert('Nog niet alle velden zijn ingevuld');
            }
        })
        textareas.forEach(textarea => {
            if (textarea.value.length == 0) {
                event.preventDefault()
                alert('Nog niet alle velden zijn ingevuld');
            }
        });
    })
}
```

## Linear-gradient

Gradients worden niet in elke browser ondersteunt. Ik gebruik overigens wel een linear-gradient voor mijn achtergrond, maar omdat deze dus niet overal wordt ondersteunt heb ik voor de achtergrond een fallback ingesteld. De background-color wordt dus overschreven door de linear-gradient, maar als linear-gradient niet wordt ondersteunt wordt gewoon de background-color gebruikt.

```css
body {
    background-color: #003a5e;
    background: linear-gradient(to right top, #051937, #003a5e, #005d75, #008077, #13a165);
    background-size: cover;
    background-attachment: fixed;
}
```

## ES6

ES6 wordt niet overal ondersteunt, daarom ben ik alle client side JavaScript in ES5 gaan schrijven. Dus geen const en let gebruiken, maar var. En geen arrow functions, maar juist normale functies gebruiken.

## forEach

forEach wordt ook niet op elke browser ondersteunt. Daarom is het beter om dan een for loop te gebruiken aangezien deze beter ondersteunt wordt. 