#Hoisting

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

