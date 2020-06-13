## Scopes
Een scope omschrijft tot welke variabele je toegang hebt. Er zijn twee soorten, global scope en local scope.

### Global scope
Wanneer je een variabele buiten alle functies of accolades `{}` declareert kun je die variabele overal in je code gebruiken, ook in functies. Deze variabele is dan gedefinieerd in de **global scope**.

Voorbeeld van een global scope:
```javascript
const hello = 'Hello CSS-Tricks Reader!'

function sayHello () {
  console.log(hello)
}

console.log(hello) // 'Hello CSS-Tricks Reader!'
sayHello() // 'Hello CSS-Tricks Reader!'
```

Er wordt geadviseerd om geen gebruik te maken van een global scope. Dit is omdat er een kans is dat je twee variabele dezelfde naam geeft.
 
Wanneer je twee variabele met `const` of `let` hebt gedeclareerd krijg je een error. 
```javascript
let thing = 'something'
let thing = 'something else' // Error, thing has already been declared
```

Als je twee variabele met `var` hebt gedeclareerd overschrijft de tweede variabele de eerste.
```javascript
var thing = 'something'
var thing = 'something else' // perhaps somewhere totally different in your code
console.log(thing) // 'something else'
```

### Local scope
Variabelen die je alleen kunt gebruiken in een specifiek stuk van je code staan in de local scope, deze noem je ook wel `local variables`.  
Je hebt twee soorten: `function scope` en `block scope`.

**Function scope**  
Wanneer je een variabele in een functie declareert kun je deze variabele alleen binnen in de functie gebruiken.

Variabele `hello` staat in de `sayHello` scope
```javascript
function sayHello () {
  const hello = 'Hello CSS-Tricks Reader!'
  console.log(hello)
}

sayHello() // 'Hello CSS-Tricks Reader!'
console.log(hello) // Error, hello is not defined
```

**Block scope**  
Wanneer je een variabele met `const` of `let` in accolades `{}` declareert, kun je deze variabele alleen in die accolades gebruiken.

```javascript
{
  const hello = 'Hello CSS-Tricks Reader!'
  console.log(hello) // 'Hello CSS-Tricks Reader!'
}

console.log(hello) // Error, hello is not defined
```

**Functies hebben geen toegang tot elkaars scopes**

```javascript
function first () {
  const firstFunctionVariable = `I'm part of first`
}

function second () {
  first()
  console.log(firstFunctionVariable) // Error, firstFunctionVariable is not defined
}
```

**Nested scopes**
Wanneer een functie gedefinieerd is in een andere functie heeft de binnenste functie toegang tot de buitenste functie maar niet andersom. Dit heet `lexical scoping`.

```javascript
function outerFunction () {
  const outer = `I'm the outer function!`

  function innerFunction() {
    const inner = `I'm the inner function!`
    console.log(outer) // I'm the outer function!
  }

  console.log(inner) // Error, inner is not defined
}
```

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

_Liew, Z. (2019, 16 januari). JavaScript Scope and Closures. Geraadpleegd op 13 juni 2020, van https://css-tricks.com/javascript-scope-closures/_

_Closures in Javascript for beginners. (2018). Geraadpleegd op 13 juni 2020, van https://www.codingame.com/playgrounds/6516/closures-in-javascript-for-beginners_


