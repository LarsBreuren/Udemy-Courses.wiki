Deze sectie is vooral gefocused op de het conditionele renderen van content. Je kan heel eenvoudig met ```V-if``` en ```V-else``` bepalen of content wel of niet moet worden gerenderen. Eenvoudig te koppelen aan bijv. een boolean in de js, true or false. Wat ik zelf in mijn projecten bij stage is vaak isLoading, hier maak ik dan een boolean van en zet ik standaard op true. Pas als de api calls binnen zijn en de alle functies klaar zet ik deze op false. Zo krijg je geen lege blokken op je pagina door bijv. een wat trage api call of functie. Erg handig!

Los van het koppelen in de JS kan je ook de v-if gebruiken met een if statement in de vue zelf, handig voor kleine dingen maar ik zou oppassen dat je niet teveel logica in de vue schrijft, dit geeft Max ook aan. Zoals hieronder zie je hoe dat werkt, voor dit soort kleine checks is het prima:

![Screenshot_1](https://user-images.githubusercontent.com/43336468/108833776-97c5cc00-75cd-11eb-9fa0-1c50f36a1e01.png)
