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