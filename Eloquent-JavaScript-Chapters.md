## **Chapter 13: JavaScript and the browser**

**Netwerken en internet**  
Computernetwerken bestaan al sinds de jaren 50. Door kabels tussen twee of meerdere computers te plaatsen waar je vervolgens data doorheen laat stromen kun je wonderbaarlijke dingen doen. 

In de jaren 80 werden machines over de hele wereld met elkaar verbonden en dit netwerk wordt het internet genoemd. Een computer kan dit netwerk gebruiken om bits naar een andere computer te sturen. Om dit succesvol te laten verlopen moeten beide computers weten wat deze bits representeren. 

Een netwerkprotocol beschrijft de communicatiestijl van een netwerk. Er zijn verschillende protocollen voor het verzenden en ophalen van een e-mail, voor het delen van bestanden en voor het beheren van computers die zijn geïnfecteerd met schadelijke software.

Het Hypertext Transfer Protocol (HTTP) is bijvoorbeeld een protocol voor het ophalen van bronnen (informatie zoals webpagina’s of afbeeldingen).  De kant die het verzoek doet moet beginnen met een regel als deze, met een naam voor de bron en de versie van het protocol dat het probeert te gebruiken: GET/index.html/HTTP/1.1. HTTP

Het Transmission Control Protocol (TCP) is een protocol dat alle met internet verbonden apparaten spreken en werkt als volgt. Één computer moet wachten of luisteren totdat andere computers ermee beginnen te praten. Om op één machine tegelijkertijd naar verschillende soorten vormen van communicatie te kunnen luisteren heeft elke luisteraar een eigen nummer (port). Een andere computer kan een verbinding tot stand brengen door verbinding te maken met een machine met het juiste portnummer.

**The web**  
Het World Wide Web is een set protocollen en formaten waarmee we webpagina’s in een browser kunnen bezoeken, om hier deel van te maken connect je een machine aan het internet en laat het luisteren naar port 80. Elk document op het Web wordt genoemd door een Uniform Resource Locator (URL) bijvoorbeeld:   http://eloquentjavascript.net/13_browser.html.   
`http://` : Deze URL gebruikt het HTTP protocol.  
`eloquentjavascript.net` : Het deel dat identificeert van welke server we het document opvragen.  
`13_browser.html` :  Het pad die het specifieke document identificeert waar we geïnteresseerd in zijn.

**HTML**  
HTML staat voor Hypertext Markup Language en is een document format gebruikt voor webpagina’s. Het bevat tekst en tags die structuur geven aan de tekst. Een HTML document heeft een head en een body. De head bevat informatie over het document zelf en de body bevat bijvoorbeeld headings en paragraphs.

Haverbeke, M. (2011). Eloquent JavaScript. Geraadpleegd van https://eloquentjavascript.net/13_browser.html

## **Chapter 14: The Document Object Model**

**Trees**  
We noemen een data structuur een tree wanneer het een branching structure heeft en een enkele goed gedefinieerde root. In het geval van de DOM dient document.documentElement als de root.
Trees worden gebruikt om structuren zoals HTML documenten en programma’s te representeren en om gesorteerde datasets bij te houden. De DOM is een representatie van alle nodes die in je HTML zitten. Alle nodes hebben een node type, hierdoor weet de computer hoe de pagina opgebouwd moet worden. Elke DOM node object heeft een nodeType property die een code bevat die het type node identificeert. Elementen hebben code 1 wat staat voor de constante property Node.ELEMENT_NODE. Text nodes die een stukje tekst vertegenwoordigen in het document krijgen code 3 (Node.TEXT_NODE). Comments hebben code 8 (Node.COMMENT_NODE).

**Moving through the tree**  
DOM nodes bevatten links naar andere nabijgelegen nodes:

![links](https://eloquentjavascript.net/img/html-links.svg)  
Ook al laat het voorbeeld alleen 1 link van elk type zien, elke node heeft een parentNode die naar de node wijst waar het deel van is. Elke element node (node type 1) heeft ook een childNodes property die verwijst naar een arrayachtig object dat de children bevat. Je zou door de hele tree kunnen bewegen met alleen deze parent en child links, maar JavaScript geeft toegang tot meerdere handige links.  
`firstChild`: wijst naar het eerste child element  
`lastChild`: wijst naar het laatste child element  
`previousSibling`: wijst naar de vorige node (zijn nodes van dezelfde parent die meteen voor of na de node komen)  
`nextSibling`: wijst naar de volgende node  

**Finding elements**  
Op deze manier kun je de eerste link in een document vinden:

```javascript
Let link = document.body.hetElementsByTagName( “a” )[0];
console.log(link.href);
```

Alle element nodes hebben een `getElementsByTagName` methode die alle elementen verzamelt met de gegeven tag name die afstammelingen zijn van die node en worden in een array-achtig object gereturnd.

Om een specifieke single node te vinden kun je het een id geven en gebruik je het `document.getElementById`.

```html
<p>My ostrich Gertrude:</p>
<p><img id="gertrude" src="img/ostrich.png"></p>

<script>
let ostrich = document.getElementById("gertrude");
console.log(ostrich.src);
</script>
```

Een derde methode is de getElementsByClassName en is het zelfde als getElementsById,  alleen wordt er gezocht op classes.

**Changing the document**  
Bijna alles van de DOM structuur kan veranderd worden. Nodes hebben een remove methode om ze van de huidige parent node te verwijderen. Om een child node toe te voegen aan een element node gebruik je `appendChild`, het wordt dan aan het einde van de lijst met children gezet. Door `insertBefore` te gebruiken kun je een child die je als eerste argument hebt opgegeven voor een ander child zetten die je als tweede argument hebt opgegeven

In code ziet dat er zo uit:  
```html
<p>One</p>
<p>Two</p>
<p>Three</p>

<script>  
let paragraphs = document.body.getElementsByTagName("p");
document.body.insertBefore(paragraphs[2], paragraphs[0]);
</script>
```

Een node kan maar op 1 plek in het document bestaan. In het voorbeeld hierboven wordt P three eerst verwijderd van het einde van het document en vervolgend voor P one gezet. Hierdoor krijg je de volgorde three, one, two.

Met `replaceNode` kun je een node vervangen met een andere. De vervangen node moet een child zijn van het element waarop het geroepen wordt.

**Creating nodes**  
Je kan ook een script schrijven dat alle images in het document vervangt met de alt text die bij de img hoort. Om dit te kunnen doen moet je niet alleen de images verwijderen maar ook een nieuwe text toevoegen op die plek. Je creëert text nodes met `document.createTextNode`

```html
<p>The <img src="img/cat.png" alt="Cat"> in the
  <img src="img/hat.png" alt="Hat">.</p>

<p><button onclick="replaceImages()">Replace</button></p> <!--wanneer je op deze button klikt wordt de functie replaceImages uitgevoerd-->

<script>
  function replaceImages() { //hier maak je een functie aan om de images te vervangen
    let images = document.body.getElementsByTagName("img"); //variabele images zijn alle img tags in het document
    for (let i = images.length - 1; i >= 0; i--) {//de loop begint aan het einde van de lijst
      let image = images[i];//variabele image is een img uit de loop
      if (image.alt) {
        let text = document.createTextNode(image.alt);//hier wordt een text node gemaakt van het alt attribuut die bij een img hoort
        image.parentNode.replaceChild(text, image);
      }
    }
  }
</script>
``` 
De loop die over de images gaat begint aan het einde van de lijst. Dit is omdat de node list die gereturned wordt door een `getElementsByTagName` live is. Dat wil zeggen dat het ge-update wordt als het document veranderd.  

Haverbeke, M. (2011). Eloquent JavaScript. Geraadpleegd van https://eloquentjavascript.net/14_dom.html
