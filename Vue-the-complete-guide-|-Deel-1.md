
# Section 1: Getting started
Vooral een intro voor Vue.JS, kleine demo hoe je een opzetje maakt voor vue met simpele commands.
Uitleg over vue en vanilla javascript, waarom zou je vue gebruiken? Vue is vooral een handige tool voor developers om snel dingen te kunnen 
bouwen die met vanilla JS meer (onnodig) tijd zouden kosten. Denk bijv aan binden van waardes of loopen door data.
Ook verteld Max kort wat je kan verwachten verder in de course en hoe je dit kunt benutten.

![Screenshot_3](https://user-images.githubusercontent.com/43336468/108831396-597add80-75ca-11eb-8da6-ac45e6a1bb9c.png)

# Section 2: Basics & Core concepts
Iets meer in depth op diverse vue attributes. Zo leer je hoe je v-bind kan gebruiken om waardes uit de js heel eenvoudig te koppelen aan elementen in de DOM. Ook leer je hoe je functies in methods kan definiëren. Om een waarde te binden aan de DOM moet je deze synthax gebruiken: ```{{ varName }}```.
Op deze manier verbind je de waarde varName, je kan deze dus wrappen in alles wat je wilt bijv: ```<h1>{{ varName }}</h1>```, erg handig!
Ook heb ik in deze sectie geleerd hoe watchers werken, erg handig als je in de gaten wilt houden of dependencies veranderen van waarde en daarop wilt reageren.

![Screenshot_2](https://user-images.githubusercontent.com/43336468/108832038-3e5c9d80-75cb-11eb-8c5b-0915b6c48a9b.png)

# Section 3: Rendering conditional content
Deze sectie is vooral gefocused op de het conditionele renderen van content. Je kan heel eenvoudig met ```V-if``` en ```V-else``` bepalen of content wel of niet moet worden gerenderen. Eenvoudig te koppelen aan bijv. een boolean in de js, true or false. Wat ik zelf in mijn projecten bij stage is vaak isLoading, hier maak ik dan een boolean van en zet ik standaard op true. Pas als de api calls binnen zijn en de alle functies klaar zet ik deze op false. Zo krijg je geen lege blokken op je pagina door bijv. een wat trage api call of functie. Erg handig!

Los van het koppelen in de JS kan je ook de v-if gebruiken met een if statement in de vue zelf, handig voor kleine dingen maar ik zou oppassen dat je niet teveel logica in de vue schrijft, dit geeft Max ook aan. Zoals hieronder zie je hoe dat werkt, voor dit soort kleine checks is het prima:

![Screenshot_1](https://user-images.githubusercontent.com/43336468/108833776-97c5cc00-75cd-11eb-9fa0-1c50f36a1e01.png)

# Section 4: Monster slayer game
Sectie 4 ging over het maken van een spel. Erg leuk om te doen en om te testen wat je geleerd hebt. 
De code ervan heb ik geupload naar de github onder de naam Monster slayer game.
( Open de index.html file om het spel te spelen )

![Screenshot_2](https://user-images.githubusercontent.com/43336468/108983833-9230ba80-768f-11eb-8fff-5dbaf4396016.png)

# Section 5: Behind the scenes
Deze sectie ging vooral over hoe vue op de achtergrond draait. Hoe de refs werken en hoe vue de DOM update. 
Ook vertelde Max hoe de lifecycle in elkaar steekt (zoals hieronder). Dit is handig om te weten als je bepaalde functie wilt runnen zoals een functie die je initiele data ophaald en de isLoading state bepaald.
![lifecycle](https://user-images.githubusercontent.com/43336468/108987290-66afcf00-7693-11eb-874a-e446be14fb4a.png)

# Section 6: Introducing components
Max heeft laten zien waren components nuttig kunnen zijn en wanneer je ze gebruikt, enkele voordelen zijn dat je code overzichtelijk blijft en zo dus beter onderhoudbaar. Maar ook dat je code makkelijk kunt hergebruiken. Het is een beetje zoals een puzzelstuk, je bouwt een pagina op met deze stukjes die je eerder als component hebt gedefinieerd.

# Section 7: Development setup
In deze sectie liet max zien hoe je een effectieve setup kunt maken.Hot-reloads, watchers, components, Vue CLI, scalable apps. The good stuff dus.
Korte uitleg over CLI, simpele manier om snel een effectieve strucuur op te zetten. Die dus veel beter scalable zijn. Ook korte uitleg over nodeJS etc. En je leert simpele commands om een basic vue App te maken.


# Section 8: Component communication
Duidelijke uitleg over de communicatie tussen components. Hoe child en parent components samenwerken. Hoe je data kan delen (props) & custom events. 

![Screenshot_4](https://user-images.githubusercontent.com/43336468/108989816-4e8d7f00-7696-11eb-8528-c7dcf40c21d3.png)

# Section 9: Diving deeper into components
Max gaat iets meer de diepte in in deze sectie, een voornamelijk verschil is de global vs local components. Tot nu hebben we voornamelijk components global geregistreerd in de demo's, echter is dit niet schaalbaar en zal snel onoverzichtelijk zijn. + de initial load wordt er flink door belast. Voor kleine apps is dit geen probleem maar zodra project groter wordt zal je dit snel merken. Ook liet max zien hoe je met slots kan bepalen welke data waar komt als je een custom component tag als parent gebruikt, erg handig om te weten.

![Screenshot_3](https://user-images.githubusercontent.com/43336468/108990497-3e29d400-7697-11eb-84f5-f8e3a5d84b5a.png)

# Section 10: Learning resources app
Een project over components, erg leerzaam. Ik heb Max stap voor stap gevolgd om tot een mooi eindproduct te komen. Code in de github.

![Screenshot_5](https://user-images.githubusercontent.com/43336468/108991170-08391f80-7698-11eb-930c-b69c9f82cbbe.png)

# Section 11: Forms
Max legt hierin uit hoe je v-model en inputs kan koppelen aan het gebruik van forms. Erg interessant om te zien hoe je vue voor dit soort dingen kan inzetten. Zeer eenvoudige validatie die je door kan koppelen aan de js. 

![sec11](https://user-images.githubusercontent.com/43336468/109138863-2156d480-775b-11eb-8975-beb6ea53497f.png)

# Section 12: HTTP requests
Tot nu toe als ik met data heb gewerkt en de pagina refresh is de data weg, zodra je de app live zet wil je natuurlijk dat die data blijft bestaan. Max laat zien hoe je dat met firebase kan doen. Doormiddel van een Axios get halen we data binnen van firebase en kunnen deze ook weer terug sturen. Ook leren we hoe je bepaalde states kunt handelen stel je hebt geen data.
Voorbeeld Axios vs fetch, kinderspel:

![Screenshot_6](https://user-images.githubusercontent.com/43336468/109139956-629bb400-775c-11eb-9c07-47cd113b9c80.png)

# Section 13: Routing
Max legt uit in deze sectie hoe je SPA's maakt met vue, en hoe je de routing hiervoor kan gebruiken. Maar ook waarom je het op deze manier moet gebruiken (geen refresh). Ipv van een ```<a href="link">Link</a>``` gebruik je ```<router-link to="/link"></router-link>``` Op deze manier gebruik je de vue routing. 

![Screenshot_8](https://user-images.githubusercontent.com/43336468/109141137-ae9b2880-775d-11eb-9e08-5a3a52adb553.png)

# Section 14: Animaties
Smooth is good, een web app voelt toch een stuk beter aan met mooie animaties. In deze sectie liet max zien hoe je o.a lists kunt animeren.
Leuk om te zien hoe je met simpele css dingen al snel veel mooier eruit kunt laten zien. Niks meer dan een simpele ease in en positie veranderingen. 
Code met de animaties is geupload naar de github. 
![Screenshot_7](https://user-images.githubusercontent.com/43336468/109142599-5bc27080-775f-11eb-8075-58e8f0e2ab13.png)

# Section 15: Vuex
Hoe groter de applicatie wordt, kan de staat en data moeilijk te beheren worden. Daarom verteld Max hoe je VUEX gebruikt.
Met VUEX kan je data storen en manipuleren en deze delen met alle components. Heel handig als je bijv standaard data hebt of een gedeelde state moet hebben. Max liet zien hoe je met actions mutations kan aansporen iets met data te doen. Misschien wat lastig in het begin, maar max legt het goed uit. Ik heb deze sectie gebruikt voor een persoonlijk project waar ik voor de app laad wat data binnenhaal en wil delen met alle components. VUEX is daar erg geschikt voor.

![Screenshot_9](https://user-images.githubusercontent.com/43336468/109143256-1e121780-7760-11eb-97c4-0d975309162a.png)

