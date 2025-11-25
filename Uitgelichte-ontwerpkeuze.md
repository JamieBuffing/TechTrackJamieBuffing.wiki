# Technische keuze — Eén component met meerdere slides i.p.v. losse schermen

Voor mijn dashboard moest ik meerdere visualisaties presenteren die samen één geheel vormen.  
Daarom moest ik een fundamentele keuze maken in hoe ik dit structureel wilde opbouwen:

> **“Gebruik ik losse componenten/schermen die van elkaar gescheiden zijn,  
> of bouw ik één grote component waarin alle slides achter elkaar bestaan?”**

Deze keuze heeft invloed op performance, state-management, duidelijkheid in de UI en onderhoudbaarheid.

---

## 🔎 Onderzoeksvraag

**“Welke structuur werkt het beste voor een doorlopend dashboard met veel datavisualisaties:  
meerdere losse componenten met eigen state, of één component met een gecontroleerde slide-navigatie?”**

---

## 🧪 Onderzoeksmethode

Ik heb twee benaderingen getest:

### Variant A — Losse schermen / losse componenten
Elke visualisatie staat in een apart component.  
Bijvoorbeeld:
- `<ProfileView />`
- `<TopGamesView />`
- `<GenreView />`
- `<AchievementView />`
- …

Navigatie tussen deze schermen gebeurt door wisselen van componenten.

### Variant B — Eén grote slide-component
Alles leeft in één container, met intern:

- `slide1`
- `slide2`
- `slide3`
- …  
en state bepaalt welke slide zichtbaar is.

Ik heb gekeken naar:

- **State-behoud**  
- **Performance**  
- **Flow en ervaring voor de gebruiker**  
- **Herbruikbaarheid van data**  
- **Complexiteit van code**  
- **Samenhang en consistentie van layout**

---

## ⚖️ Vergelijking van beide opties

### 🅰 Losse componenten / losse views

**Voordelen**
- Kleinere bestanden  
- Helder per component gescheiden  
- Makkelijk herbruikbaar  

**Nadelen**
- Je verliest “context” tussen onderdelen  
- Data moet vaker opnieuw geladen worden  
- Navigatie voelt versnipperd  
- Layout verschilt sneller per onderdeel  
- Overgangen zijn minder vloeiend  
- Alle state moet gedeeld worden via stores of props → meer complexiteit

---

### 🅱 Eén component met slides

**Voordelen**
- **Alle data blijft in memory**  
- **Vloeiende overgangen** tussen slides  
- Dashboard voelt als één verhaal  
- Geen dubbele fetch-calls  
- Perfect voor scenario’s waar je telkens “door” wil naar de volgende visualisatie  
- Minder state-management nodig (alles is lokaal beschikbaar)

**Nadelen**
- Component kan groter worden  
- Je moet navigatiesturing zelf maken (simpel in jouw setup)  
- Je moet bewust nadenken over structuur & opdeling

---

## 📊 Samenvattende vergelijking

| Aspect                | Losse componenten | 1 Component + slides |
|----------------------|------------------|----------------------|
| Data behouden        | ❌ Vaak opnieuw laden | ⭐ Blijft actief       |
| Flow / ervaring      | ❌ Fragmentarisch   | ⭐ Doorlopend verhaal |
| Performance          | ❌ Meer mounts      | ⭐ Minder overhead     |
| Layout               | ❌ Verspringt       | ⭐ Volledig consistent |
| State-management     | ❌ Stores/props     | ⭐ Interne state       |
| Geschikt voor storytelling | ❌ Niet echt | ⭐ Ja, perfect |

---

## ✅ Conclusie

Ik heb gekozen voor **één component met meerdere slides** omdat deze aanpak het beste past bij:

- de doorlopende **dashboard-flow**  
- het feit dat bijna alle data **hergebruikt** wordt  
- het belang van een **snelle, soepele ervaring**  
- een **visueel consistent** ontwerp  
- **weinig state-complexiteit**  

Door alles binnen één component te houden voelen de slides als hoofdstukken van dezelfde presentatie.  
Dat maakt de ervaring intuïtiever, rustiger en sneller — precies wat een dashboard nodig heeft.

---

## 🔁 Reflectie

### ✔ Wat goed werkte
- De flow voelt logisch en helder  
- Ik kon data hergebruiken zonder extra fetches  
- De UI bleef consistent, waardoor elke slide “bij elkaar hoorde”  
- Het maakte de navigatie eenvoudig en direct

### ❗ Wat nog beter kan
- De component wordt groot → opsplitsen in subcomponents helpt, maar kan nog verder  
- Sommige stukken slide-logica kunnen generieker  
- De slide-navigatie kan uitbreidbaarder (bijv. keyboard, gestures)

### 🎯 Wat ik heb geleerd
Deze keuze heeft mij geholpen om bewust na te denken over:

- hoe je UI-structuur impact heeft op gebruikservaring  
- waarom state-management eenvoudiger kan dan ik dacht  
- hoe je data tussen verschillende visualisaties logisch kunt hergebruiken  
- hoe je ontwerp en techniek samenkomen in één consistente flow

Uiteindelijk bleek één slide-component niet alleen de meest logische optie,  
maar ook de optie die het dashboard technisch en visueel het sterkst maakte.
