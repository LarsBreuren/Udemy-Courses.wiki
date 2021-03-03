# Section 16: Project find a coach
Combinatie van Routing, VUEX & components. De project code staat op de github onder de naam "Find a coach".
In dit project heb ik geleerd hoe de losse vue functionaliteiten samen kunnen werken om een goede opzet voor een applicatie te maken.
Een erg leerzaam project, dingen zoals filteren is heel eenvoudig met vue, combineer dit met leuke animaties en je hebt een erg goed uitziende en werkende applicatie. 

![screenshot-www udemy com-2021 03 01-11_08_32](https://user-images.githubusercontent.com/43336468/109482673-93425d00-7a7e-11eb-83c7-b3949eab4c46.png)


# Section 17: Vue & Authentication
In deze sectie heb ik geleerd hoe authenticatie in Vue werkt. Bijv, rollen toewijzen als je inlogged.
En ook hoe je bijv een loading en error state toevoegd. Ipv dat de server een sessie aanmaakt, maakt de server nu een token aan die vue kan gebruiken om users toegang te geven tot bepaalde data (zodra de logindata correct is).
Ik heb geleerd hoe je met de authentication kan inloggen op een SPA zoals vue.

# Section 18: Optimizing & deploying vue apps
Tot nu toe was alles local, wat prima is tijdens development. Maar uiteindelijk moet je het live zetten, maar hoe doe je dat goed?
Dus van development naar production. Deze sectie was erg nuttig om erachter te komen waar je aan moet denken om een vue app live te krijgen. Bijv. SEO (head) data, routing en welke files je nodig hebt. Ik ben bezig met mijn portfolio site en mede door deze sectie heb ik deze live gekregen.

![screenshot-www udemy com-2021 03 01-11_25_07](https://user-images.githubusercontent.com/43336468/109484536-d69dcb00-7a80-11eb-87e0-8a01d9a6bfd0.png)

# Section 19: The composition API
In deze sectie hebben we de grootste toevoeging van vue3 bekeken: De composition API.
Door de composition API kan je components op een andere manier schrijven, maar niet heel anders.
De grootste verandering is de manier hoe je JS schrijft. De composition API is optioneel, dus je kan nog steeds old school components schrijven.
De template code is ongewijzigd, dus dus syntax ```{{ userName }}``` is nog steeds de standaard.
De JS is gewijzigd en setup is toegevoegd zoals op de screenshot hier beneden:

![screenshot-www udemy com-2021 03 01-11_32_01](https://user-images.githubusercontent.com/43336468/109485320-d3efa580-7a81-11eb-8d99-c03d54e7bf0d.png)

# Section 20: Reusing functionality: Mixins & Custom composition functions
code hergebruiken met de composition API, om een applicatie schaalbaar te maken is dit erg handig om te leren. Dat is dan ook de focus van deze sectie. De makkelijkste manier die Max laat zien is global mixins, op deze manier kan je data eenvoudig hergebruiken. 

Beschrijving mixing: "Mixins are a flexible way to distribute reusable functionalities for Vue components. A mixin object can contain any component options. When a component uses a mixin, all options in the mixin will be “mixed” into the component’s own options." -- vuejs.org

![screenshot-www udemy com-2021 03 01-11_35_35](https://user-images.githubusercontent.com/43336468/109485895-7ad44180-7a82-11eb-906c-b92086c2910f.png)

# Section 21: Roundup
Een (voorlopige) course roundup, geen course.

# Section 22: Vue 2 to Vue 3 Migration
Max legt hier uit hoe Vue 3 geïntroduceerd wordt in deze section. Door middel van een Phased release process.
Nieuwe features of verandering van Vue 3 zijn o.a
- Vue instances worden nu gemaakt met ```createApp()```.
- Data option moet nu altijd een method zijn.
- Components worden nu geregistreerd op app ipv op de Vue global object.
- Transition components ```v-enter``` is nu ```v-enter-from```.
- Vue router wordt nu gemaakt met ```createRouter()```.
- Vux store wordt nu gemaakt met ```createStore()```.
- Nieuw teleport component
- Fragments
- Composition api's (optioneel).

# Section 23: Getting started [VUE2]
Introductie naar de volgende sections, enkel informatie videos over de course.

# Section 24 & 25: Using VueJS to interact with the DOM & Using conditionals and rendering lists
Gedetailleerd bekeken hoe de template syntax werkt en hoe je hier reactive web apps mee kan maken.
Focus op conditional rendering door middel van bij ```v-if``` & ```v-else```.
Ook hoe je met bijv. eenvoudige code de DOM kunt beinvloeden.
Ook laat max zien hoe je bijvoorbeeld "raw HTML" kunt outputten in de DOM, erg handig als je met data van bijv. een headless CMS werkt.
Max heeft ook laten zien hoe je met ```v-for``` door data heen kunt loopen.
Dit werkt heel eenvoudig en vervangt de loops die je kent in traditioneel javaScript.
Een voorbeeld:
 ```
<ul id="example-1">
  <li v-for="item in items" :key="item.message">
    {{ item.message }}
  </li>
</ul>
```
# Final project | The stock trader
Een wat groter project dat bijna alles van de guide gebruikt. 
Het is een stock trader app, met portfolio, stocks en save & load function.
Je kan stocks kopen, en de prijzen veranderen als je de dag veranderd. Een soort simulatie van het echte traden.
Erg leuk project om te doen, ik heb deze gedaan met hulp van de videos in de guide. Final code staat in de github.

![Screenshot_10](https://user-images.githubusercontent.com/43336468/109818640-7bf8a080-7c33-11eb-85e9-7ca5bf74baab.png)


Verdere sections zijn Vue2

