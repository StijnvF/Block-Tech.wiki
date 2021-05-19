## Standaard gedrag

Hoisting is JavaScript's standaard gedrag om alle declarations naar de bovenkant van de huidige scope te verplaatsen (bovenkant van huidige script of functie).

Wat dit dus betekent is dat de variabele gebruikt kan worden voordat hij gedeclareerd is. In het voorbeeld hieronder kan je zien dat in beide gevallen de uitkomst hetzelfde is. Dit komt dus omdat door middel van hoisting de variabele naar de bovenkant van de scope wordt verplaatst. En dit zorgt er voor dat hij gebruikt kan worden voordat hij in de code gedeclareerd is.

```JS
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element

var x; // Declare x
```

```JS
var x; // Declare x
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element
```

## let en const

`Let` en `const` worden ook gehoist (verplaatst naar de bovenkant van de code) maar zij worden niet gedigitaliseerd. Dit betekent dat de variabelen wel bekend zijn alleen kunnen ze niet gebruikt worden.

Wanneer je een `let` gebruikt voordat deze gedeclareerd is zal resulteren in een `ReferenceError`

```JS
carName = "Volvo";
let carName;
```
Wanneer je een `const` gebruikt voordat deze gedeclareerd is zal dit resulteren in een syntax error, dit betekent dat de code niet zal runnen.

```JS
carName = "Volvo";
const carName;
```
## Functie hoisting
Functie decleraties zijn hoisted, en daarom beschikbaar als ze nodig zijn. belangrijk is dat je de functie declaratie gebruikt om er voor te zorgen dat het hoisted is. Wanneer je een funcitie expression gebruikt dan zal dit niet hoisted zijn.

**Functie declaratie**
```JS
hoisted(); // Output: "This function has been hoisted."

function hoisted() {
  console.log('This function has been hoisted.');
};
```
**functie expression**
```JS
expression(); //Output: "TypeError: expression is not a function

var expression = function() {
  console.log('Will this work?');
};
```

## Best practice
Als je bugs wilt voorkomen dan is het goed om altijd alle variabelen boven aan de scope te declareren. Dit is dus ook de manier hoe JavaScript het doet.

## Bronnen
* Wakio, M. (2021, 25 april). Understanding Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript#hoisting-classes
* JavaScript Hoisting. (z.d.). W3c. Geraadpleegd op 17 mei 2021, van https://www.w3schools.com/js/js_hoisting.asp