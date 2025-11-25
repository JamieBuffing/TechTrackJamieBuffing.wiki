# Coding standards

In dit document beschrijf ik welke afspraken ik heb gemaakt over mijn code-stijl in dit project.  
Het gaat vooral over **naamgeving**, **structuur** en **refactoring / DRY**.

---

## 1. Naamgeving

### 1.1 camelCase als standaard

Ik gebruik overal **camelCase** voor namen in mijn code. Dat betekent:

- **Bestandsnamen** (waar mogelijk)
- **id-attributen**
- **class-namen**
- **functies en variabelen**

Voor componenten probeer ik een duidelijke opbouw te gebruiken:

> **[wat is het]**-**[specificatie]**  
> Bijvoorbeeld: `buttonSteam`

Zo kun je aan de naam zien wat voor soort component het is en waar het voor bedoeld is.

### 1.2 Uitzondering: slides

Mijn project bestaat uit één grote `.svelte` pagina waarin ik met **slides** werk.  
Elke slide heeft een eigen “blok” in de UI (en eigen data).

De slides zelf heb ik bewust simpel genoemd:

- `slide1`
- `slide2`
- `slide3`
- …

Dit wijkt af van de rest van mijn naamgeving, maar ik vind het hier juist handig omdat:

- de **volgorde** belangrijk is
- het in de code direct duidelijk is over welke slide het gaat
- ik de logica in mijn hoofd ook als “slide 1, slide 2, …” zie

---

## 2. Structuur & bestanden

### 2.1 Eén hoofdcomponent met meerdere slides

Ik heb ervoor gekozen om de toepassing op te bouwen vanuit **één Svelte-pagina** met daarin meerdere slides.  
Per slide heb ik:

- een eigen **sectie** in de Svelte-template
- eigen **data** (meestal via een API-call)
- eigen **visualisatie** (bijvoorbeeld grafieken of lijsten)

De slides delen daardoor wel wat styling en basisstructuur, maar hebben ieder hun eigen inhoud en logica.

### 2.2 Scheiding van logica en presentatie

- De **Svelte-componenten** zijn vooral verantwoordelijk voor:
  - het tonen van data
  - het reageren op user input (selecties, knoppen, etc.)

- De **API-logica** heb ik zoveel mogelijk in aparte bestanden geplaatst (zie refactoring hieronder), zodat:
  - mijn componenten leesbaarder blijven
  - ik fetch-logica maar op één plek hoef te onderhouden

---

## 3. Refactoring

### 3.1 Lange functies opsplitsen

In het begin had ik voor **elke slide** in hetzelfde `+server.js`-bestand een eigen API-call en verwerkingslogica staan.  
Dat werd al snel onoverzichtelijk en lastig te onderhouden.

Daarom heb ik de API-logica **uit elkaar getrokken** en verplaatst naar een los bestand:

- `steamApi.js`

In dit bestand staan nu:

- de **basisinstellingen** voor de verschillende Steam-API’s
- de **functies** die de fetch-calls doen
- de logica om de ruwe responses alvast een beetje op te schonen

Mijn Svelte-code kan daardoor veel simpeler blijven en roept alleen nog maar dingen aan als:

- `getTopGames(steamId)`  
- `getAchievements(steamId, appId)`  
- `getFriendsStats(steamId)`  

In plaats van overal losse `fetch(...)` calls met lange URL’s.

---

## 4. DRY (Don’t Repeat Yourself)

### 4.1 Eén plek voor API-basis-URLs

Om herhaling te voorkomen, heb ik de basis van de API-URLs in **constanten** gezet, bijvoorbeeld:

```js
const STEAM_WEB_BASE = "https://api.steampowered.com";
const STEAM_STORE_BASE = "https://store.steampowered.com/api";
```

Deze constants gebruik ik vervolgens in al mijn API-functies.  
Voordelen:

- als er een endpoint wijzigt, hoef ik dat **maar op één plek** aan te passen
- mijn fetch-calls blijven korter en beter leesbaar
- het voorkomt typefouten in lange URL’s

### 4.2 Gedeelde logica hergebruiken

Alle API-calls zitten in één bestand (`steamApi.js`), waardoor ik:

- dezelfde basislogica kan hergebruiken (bijv. error-handling, parsing)  
- niet overal opnieuw dezelfde fetch-structuur hoef te schrijven  
- snel een nieuw endpoint kan toevoegen met eenzelfde patroon

---

## 5. Samenvatting

- Ik gebruik **camelCase** voor vrijwel alle naamgeving in mijn project.  
- Slides hebben bewust simpele namen als `slide1`, `slide2`, omdat volgorde daar belangrijk is.  
- De logica is opgesplitst: Svelte voor presentatie, aparte bestanden voor data / API.  
- Met `steamApi.js` en gedeelde constants houd ik de code **DRY**, overzichtelijk en makkelijk aanpasbaar.
