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





