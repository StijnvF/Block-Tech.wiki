## Scope

Het concept van scope is de toegankelijkheid van de variables, functions en de objects van je code, en dit in specifieke secties van je code.
Met andere woorden, scope bepaalt de zichtbaarheid van variables en andere recources in areas van je code.

In Javascript zijn er twee soorten scope
* Global scope
* Local scope

### Global scope
De scope is standaard global . Binnen een javascript bestand is er maar een global scope. Alles wat in de global scope staat is overal in dat bestand beschikbaar.

```JS
var name = 'Stijn';
function logName() {
    console.log(name); // 'name' is accessible here and everywhere else
}
logName(); // logs 'Stijn'
```

### Local scope
Variables die in een function staan zitten in de local scope. Deze variables zijn alleen beschikbaar binnen deze functie. Dit betekend dat de namen van deze variables ook hergebruikt kunnen worden in ander functies.

```JS
function sayHi(){
    var msg = "Hello!";
    console.log(msg);
}
console.log(msg); // error: msg not defined
sayHi(); // "Hello!"
```

**Function scope**

De Function scope is alles binnen een specifieke function. Als je een variabele hebt in een functie dan is deze alleen beschikbaar binnen die functie. Als deze probeert aan te spreken buiten deze functie dan krijg je een error.

```JS
function sayHi(){
    var message = "Hello!";
    console.log(msg);
}
console.log(message); // error: message not defined
sayHi(); // "Hello!"
```
