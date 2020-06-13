## JavaScript hoisting
Hoisting is een mechanisme van JavaScript waar variabelen en functie declaraties verplaatst worden naar de top van hun scope. Nog voor de code uitgevoerd wordt. Variabelen en constanten gedeclareerd met `let` en `const` worden niet gehoist.

### JavaScript declarations are hoisted
Een variabele kan gedeclareerd worden nadat het wordt gebruikt.

```javascript
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x;                     // Display x in the element

var x; // Declare x
```

### JavaScript initializations are not hoisted
Dit geeft y is undefined:
```javascript
var x = 5; // Initialize x

elem = document.getElementById("demo"); // Find an element
elem.innerHTML = x + " " + y;           // Display x and y

var y = 7; // Initialize y
```
Dit komt doordat de declaratie `var y` wordt gehoist naar boven maar de initialisatie `= 7` niet. Het beste is dus om altijd de variabelen te declareren in het begin van elke scope.

_w3schools. (zd). JavaScript Hoisting. Geraadpleegd op 13 juni 2020, van https://www.w3schools.com/js/js_hoisting.asp_
