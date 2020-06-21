## Context
Context in JavaScript is gerelateerd aan objecten. Het verwijst naar het object binnen de functie die wordt uitgevoerd. `this` verwijst naar het object waarin de functie wordt uitgevoerd.

***

## Execution context
Wanneer JavaScript een script uitvoert creëert het execution contexts. Elke execution context heeft twee fases: de creation fase en execution fase.

**Creation fase**  
Wanneer een functie is aangeroepen maar nog niet is uitgevoerd, voert JavaScript het volgende uit
* Alle variabelen en functies worden opgeslagen in het geheugen.
* Een scope chain wordt gecreëerd
* De waarde van `this` wordt bepaald 
 
**Execution fase**  
JavaScript begint met het uitvoeren van de code.

### Call stack
JavaScript gebruikt een **call stack** om execution contexts te beheren, omdat het maar één taak tegelijk kan uitvoeren. Er zijn twee execution contexts: de Global Execution Context en Function Execution Context.  

De Global Execution Context wordt gecreëerd voordat de code wordt uitgevoerd. JavaScript duwt deze vervolgens bovenop de call stack.

Wanneer een functie geroepen wordt creëert JavaScript een Function Execution Context voor de functie, duwt deze bovenop de call stack en begint met het uitvoeren van de functie.  

Het script stopt wanneer de call stack leeg is.

***

### Global execution context

Buiten elke functie in een global execution context verwijst `this` naar de global object, in de browser is dat het window object.

``` javascript
console.log(this);
//Window {parent: Window, opener: null, top: Window, length: 1, frames: Window, …}
```
Bovenstaande code in de browser geeft het window object terug. Dit komt doordat het window object een global object is in de browser en wanneer `this` alleen staat verwijst het naar het global object.

***


### Function execution context

***


### Bronnen
_https://medium.com/@umorensamuel/understanding-javascript-contexts-3505597d3a2d_

_https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e_

_https://www.javascripttutorial.net/javascript-call-stack/_

_https://www.javascripttutorial.net/javascript-execution-context/_

_http://tramaine.me/blog/javascript-variables-and-functions-are-hoisted-prior-to-execution#:~:text=The%20Execution%20Context,and%20functions%20into%20memory%20space._

_https://codeburst.io/js-demystified-04-execution-context-97dea52c8ac6_

