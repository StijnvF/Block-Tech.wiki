## Wat is een closure?

Een JavaScript closure is een feature waarbij de inner functie toegang heeft tot de variabele die gedeclareerd zijn in de outer functie, zelfs als hij later word uitgevoerd. De inner functie heeft toegang tot de outer functie's scope.

### Scope chains
* Het heeft toegang to zijn eigen scope - variabele die gedefineerd worden tussen de curley brackets
* Toegang tot de variabele van de buitenste functie
* Toegang tot de global variabelen

```JS
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```
Wat intessant is aan dit stukje code is dat de `displayName()` inner functie al returned uit de outer functie voor dat deze uitgevoerd is. Dit werkt dus omdat je closures heb in JavaScript. Een closure is een combinatie van een functie en de lexical environment waarin de functie werd gedeclareerd. Deze omgeving bestaat uit alle locale variabele die in de scope waren op het moment dat closure was gemaakt.

## Bronnen
* Closures - JavaScript | MDN. (2021, 27 april). Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
* JavaScript Hoisting. (z.d.). W3c. Geraadpleegd op 17 mei 2021, van https://www.w3schools.com/js/js_hoisting.asp