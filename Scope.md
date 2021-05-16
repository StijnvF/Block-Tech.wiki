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

**Block scope**

Block scope gaat over je code binnen in de curly brackets. `Let` en `Const` zijn block scoped, dit houdt in dat de variabele die zij declairen alleen beschikbaar zijn in dat blok code. Blocks met `if`, `for` of `while` maken hun eigen scope en daarom zullen de variabelen die worden aangegeven met `let` en `const` alleen beschikbaar zijn binnen dat blok code.

```JS
if (true) {
    // this 'if' conditional block doesn't create a scope

    // name is in the global scope because of the 'var' keyword
    var name = 'Hammad';
    // likes is in the local scope because of the 'let' keyword
    let likes = 'Coding';
    // skills is in the local scope because of the 'const' keyword
    const skills = 'JavaScript and PHP';
}

console.log(name); // logs 'Hammad'
console.log(likes); // Uncaught ReferenceError: likes is not defined
console.log(skills); // Uncaught ReferenceError: skills is not defined
```

### Bronnen
* Pavlutin, D. (2020, 24 april). A Simple Explanation of Scope in JavaScript. Dmitri Pavlutin Blog. https://dmitripavlutin.com/javascript-scope/
* Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript