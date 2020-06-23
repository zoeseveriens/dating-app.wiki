## Glitch
### Maak een .env_sample aan
Creëer in je map die je wilt deployen eerst een file genaamd `.env_sample`. De .env file die je al hebt wordt namelijk niet mee gedeployed naar Glitch. Vervolgens kopieer je in `.env_sample` je huidige .env variabelen **MAAR** vervang je deze voor nu door dummy variabelen.

### Import van Github
Vervolgens ga je naar _glitch.com > New project > Import from GitHub > plak volledige URL van je repository > ok_

### Verander .env_sample
Als laatst verander je `.env_sample` naar `.env`, je ziet nu ook een klein slotje naast de file staan. Nu kun je je dummy variabelen veranderen door de echte variabelen.

**Pros**
* Het is een web editor in de browser, nadat je je code gedeployed hebt kun je deze direct editen in Glitch

**Cons**
* Je code op Git synchroniseert niet automatisch met Glitch, je moet je files dus steeds opnieuw uploaden 
***
## Heroku

### PORT
Heroku gebruikt een eigen port, deze wordt willekeurig gekozen wanneer je de server opstart. Als je je port van te voren al aangeeft kan die port misschien niet beschikbaar zijn. Hierdoor is het belangrijk om in de server het volgende aan te geven
```javascript
.listen(process.env.PORT || 3000)
```
Door `||` te gebruiken kun je alsnog een een eigen port aangeven. `||` staat voor 'of'.

### Procfile
Maak een nieuwe file aan genaamd `Procfile` en plak het volgende erin:   
`web: node <naam van server file>`  
In ons project is dat dus    
`web: node index.js`  
Dit is belangrijk want Heroku moet weten welk command uitgevoerd moet worden om je app te starten.

### Download & installeer Heroku CLI
Voer de volgende commands uit in je terminal  
`$ brew tap heroku/brew && brew install heroku`  
`$ heroku login`

### Maak een nieuwe app aan
Ingelogd op heroku.com ga je naar _New > Create new app > vul de data in > Create_

### Voeg heroku remote toe aan bestaande Git repository
`$ heroku git:remote -a <app naam>`

### Push files naar master branch op Heroku
`$ git push heroku master`

_https://www.freecodecamp.org/news/how-to-deploy-a-nodejs-app-to-heroku-from-github-without-installing-heroku-on-your-machine-433bec770efe/_


