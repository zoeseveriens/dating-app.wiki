## Closures
Een closure is een functie die toegang heeft tot de variabele van een andere functie's scope. Dit krijg je door een functie binnen in een andere functie te maken, de binnenste functie is hier de closure. De buitenste functie heeft geen toegang tot de binnenste functie

De functie `sayName()` is hier de closure:
```javascript
function buildName(name) { 
    var greeting = "Hello, " + name + "!"; 
    var sayName = function() {
        var welcome = greeting + " Welcome!";
        console.log(greeting); 
    };
    return sayName; 
}

var sayMyName = buildName("John");
sayMyName();  // Hello, John! Welcome!
```

De functie `sayName()` heeft zijn eigen local scope met de variabele `welcome` en heeft ook toegang tot de buitenste functie `buildName()` met variabale `greeting`.