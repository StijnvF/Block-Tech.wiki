# Context (`this`)

Veel developers halen Scope en Context door elkaar. Maar ze zijn niet hetzelfde ding. Context word gebruikt om te verwijzen naar de waarde van `this` in een specifiek gedeelte van je code. Scope verwijst naar de zichtbaarheid van variabelen en Context naar de waarde hiervan in dezelfde scope.

In JavaScript word `this` dus gebruikt als een verwijzing naar een object.

Dit is een voorbeel in JS van een verwijzing met `this`
```JS
var person = {
  firstName: "John",
  lastName : "Doe",
  id       : 5566,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};
```
### Global context
Wat zou je denken als iemand zou zeggen: "`this` is verry worrying" zonder enige reden en gewoon aan de start van een gesprek zonder context. Dan zou je waarschijnlijk `this` gaan koppelen aan iets wat net is gebeurt of met iets dat relevant is voor die situatie.

Dit gebeurt heel veel in je browser. Wanneer je een console log doet met daarin `this` is het resultaat wat je daarin terug krijg het window object.

### Function context
Context in JavaScript is gerelateerd aan objecten. Het refereert naar het object binnen de functie die wordt gerunt. `This` refereert naar het object waar die functie in wordt uitgevoerd.

### Voorbeelden
```JS
var person = {
  firstName: "John",
  lastName : "Doe",
  id       : 5566,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};
```
* `this` refereert hier naar het object "person" en is person is hier dus de owner van this

```JS
var x = this;
```
* Wanneer `this` alleen word gebruikt is het global object de owner oftwel het window object

```JS
function myFunction() {
  return this;
}
```
* In een functie die standaart is de owner van `this` het global object, oftewel het window object.

```JS
"use strict";
function myFunction() {
  return this;
}
```
* JavaScript `strict mode` staat niet toe dat er een default binding is. `this is dus undefined. 





## Bronnen
* Ahmed, H. (2019b, juli 8). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript
* Witkowski, M. (2020, 16 januari). The many faces of `this` in javascript - Pragmatists. Medium. https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e
* JavaScript this. (z.d.). W3c. Geraadpleegd op 17 mei 2021, van https://www.w3schools.com/js/js_this.asp






