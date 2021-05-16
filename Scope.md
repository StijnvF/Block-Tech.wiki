## Scope

Het concept van scope is de toegankelijkheid van de variables, functions en de objects van je code, en dit in specifieke secties van je code.
Met andere woorden, scope bepaalt de zichtbaarheid van variables en andere recources in areas van je code.

In Javascript zijn er twee soorten scope
* Global scope
* Local scope

De scope is standaard global . Binnen een javascript bestand is er maar een global scope. Alles wat in de global scope staat is overal in dat bestand beschikbaar.

```JS
var name = 'Stijn';

console.log(name); // logs 'Stijn'

function logName() {
    console.log(name); // 'name' is accessible here and everywhere else
}

logName(); // logs 'Stijn'
```