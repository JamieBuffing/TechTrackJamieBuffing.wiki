# Coding standards

## De naamgeving
Wat heb ik gedaan aan de naamgeving.
- Ik wil al mijn naamgevingen in camelCase schrijven
> * bestand naamgeving 
> * id naamgeving 
> * class naamgeving 
> * function naamgeving
- Ik wil proberen om het op te bouwen uit **[wat is het component]**-**[Specificeren]** Bijvoorbeeld **buttonSteam**
<br>

Maar ik heb wel 2 uitzonderingen.

Als eerst:
.attr('id', `avatar-${p.steamid}`)

Hier gaat het over de avatar van gebruikers die opgeslagen moeten worden maar omdat de steamid een string aan nummers is wil ik niet avatar76561198413110180 Dan vind ik het netter om neer te zetten avatar-76561198413110180

Ik bouw mijn project op in slides op 1 .svelte pagina<br>
Maar de slide heb ik naamgegeven door **slide1, slide2 slide3** enz. enz.<br>
En de componenten op die pagina die de verschillende grafieken en visualisaties maken heb ik bijpassend naam gegeven.<br>
Namelijk: **[de slide].[nummer van component]**
<br><br>
Voor **slide2.svelte** zijn er bijvoorbeeld de volgende componenten
> * slide2.1.svelte    // Donut chart
> * slide2.2.svelte    // Bar chart

***

## Refactoring
Hier ga ik het hebben over wat ik gedaan aan refactoring in mijn project.
### Lange functies
Ik had eerst voor elke slide in dat +server.js bestand een api call. Maar dit heb ik uit elkaar gehaald.
Nu heb ik een apart bestand steamApi.js in dit bestand heb ik nu de de basisdelen van de api's staan en alle functies voor de api fetch calls.


### Dry 
(Don't Repeat Yourself)
Ik heb om te beginnen alle api calls in 1 bestand staan en die kunnen dan per soort call hergebruikt worden. Ook heb ik daarin dus al de basis delen van de api endpoints staan.

const STEAM_WEB_BASE = 'https://api.steampowered.com';
const STEAM_STORE_BASE = 'https://store.steampowered.com';

En die const worden in de calls aangeroepen inplaats van dat ik ze steeds type.
Maar mochten de endpoints ooit veranderen hoef ik het dus alleen daar aan te passen