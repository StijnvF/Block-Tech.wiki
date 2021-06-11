## Wat is een closure?


Een JavaScript closure is een simpel gezegt een functie die in een andere functie zit. Het ziet er uit als elke andere functie en er is niks voor nodig om het 'aan' te zetten. Het moet simpelweg een functie zijn in een andere functie. Je zou dit kunnen doen met `function` of met `const` of zelf gewoon met `var`.

Een closure heeft volledige toegang tot de variabele die gedeclared zijn binnen zichzelf. Ook heeft de closure toegang tot elke variabele of functie in de global scope. Omgekeerd zijn alle variabelen en functies binnen de closure niet toegankelijk voor alle funcities waar de closure plaatsvind, en natuurlijk zijn ze ook niet toegankelijk voor alles in de global scope.

## Scope chains
* Het heeft toegang to zijn eigen scope - variabele die gedefineerd worden tussen de curley brackets
* Toegang tot de variabele van de buitenste functie
* Toegang tot de global variabelen

De afbeelding hieronder geeft wat meer inzicht in de die scope chains

![](https://github.com/StijnvF/Block-Tech/blob/main/Wiki_img/closures.png)

## Voorbeelden van closure
Hieronder zie je een voorbeeld van closures:

```JS
function outer() {
   var b = 10;
   function inner() {
        
         var a = 20; 
         console.log(a+b);
    }
   return inner;
}
```
Je ziet hier twee functies, de `outer` functie en de `inner` functie. Bij `outer` heb je een varabele `b` en wordt de `inner` functie gereturnt. Bij de `inner` functie heb je een variabele `a` en acces je de variabele `b` uit de `outer` functie.

De scope van de variabele `b` is gelimiteerd  tot aan de `outer` functie. En de scope van de variabele `a` is gelimiteerd tot de `inner` functie.


Hieronder nog een voorbeeld van closures:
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

## Mijn mening over closure
Toen ik begon met lezen over closure vond ik het heel moeilijk om te begrijpen. Maar inmiddels is het een stuk duidelijker. Het is eigenlijk een heel klein en simpel begrip waar je altijd al gebruik van maakt in JS, alleen nu koppel je er een naam en begrip aan. Ik kan niet zeggen dat ik het begrip volledig begrijp, ik blijf het nog een beetje vaag vinden. Wel begrijp ik nu dat het een super vaak voorkomend ding is binnen JS en dat het belangrijk is om goed te begrijpen.

## Bronnen
* Closures - JavaScript | MDN. (2021, 27 april). Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
* JavaScript Hoisting. (z.d.). W3c. Geraadpleegd op 17 mei 2021, van https://www.w3schools.com/js/js_hoisting.asp
* Lempesis, D. (2019, 19 maart). Closures Explained, Simply - Daniel Lempesis. Medium. https://medium.com/@daniellempesis/closures-explained-simply-e83680793e4f
* Ram, P. (2019b, augustus 29). A simple guide to help you understand closures in JavaScript. Medium. https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4