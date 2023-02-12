In de bouwfase realiseer ik de beslissingen uit de ontwerpfase in Node, HTML en CSS.


## 1. Visitekaartje in Node

In de eerste bouwfase, bouw ik het voorbeeld van mijn visitekaartje uit Sprint 1 exact na in Node.
Eerst heb ik de mappen onder public ingericht als [public/styles](https://github.com/mcphendriks/connect-your-tribe-profile-card/tree/main/public/styles). Om vervolgens mij CSS te implementeren. De HTML heb ik geplaatst in de index.ejs 


## 1. Visitekaartje met REST API en JSON

Deze code in geschreven in CSS, ik heb hier gebruikt gemaakt van custom properties om de stijl te vereenvoudigen en consistent te houden. 

```
:root {
  --background-clr: linear-gradient(
    89.54deg,
    #0b1944 10.58%,
    #2498c9 39.03%,
    #d9d9d9 64.72%,
    #fffbf5 91.26%
  );
  --line-height: 1.5;
  --font-weight: 400;
  --font-title-size: 1.25rem;
  --font-paragraph-size: 1rem;
}
```

Deze code is geschreven in JavaScript en doet een ophaal API verzoek om gegevens op te halen van de URL. fetch(), wordt gebruikt om een ​​callback-functie uit te voeren die wordt uitgevoerd wanneer de Promise is opgelost. De await wordt gebruikt om te wachten op de voltooiing van de Promise, voordat u doorgaat naar de volgende code regel.

```
const url ='https://whois.fdnd.nl/api/v1/member/mcphendriks'
const data = await fetch(url).then((response) => response.json())
```
Deze code is geschreven in JavaScript (EJS). In (src) plaats ik de member.avatar waarde, deze waarde is een object dat wordt doorgegeven aan de EJS-template. 

```
<img src="<%- member.avatar %>" alt="/">  
<h1>Hi, my name is <%- member.name %></h1>
```
