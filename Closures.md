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
Wat intessant is aan dit stukje code is dat de `displayName()` inner functie 