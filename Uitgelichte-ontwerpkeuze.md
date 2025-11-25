# Technische keuze — Eén component met meerdere slides i.p.v. losse schermen

Voor mijn dashboard wou ik meerdere visualisaties presenteren die samen een geheel worden.  
Daarom moest ik een keuze maken in hoe ik dit wou opbouwen:

> **Gebruik ik losse componenten/schermen die van elkaar gescheiden zijn,  
> of bouw ik één grote component waarin alle slides achter elkaar bestaan?**

Deze keuze heeft invloed op snelheid, stabiliteit, duidelijkheid in de simpliciteit.

---

## 🔎 Onderzoeksvraag

**Welke structuur werkt het beste voor een dashboard met veel datavisualisaties:  
meerdere losse componenten, of een component met een gecontroleerde slide-navigatie?**

---

## 🧪 Onderzoeksmethode

Ik heb twee benaderingen bekeken:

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

- **Snelheid**  
- **Stabiliteit**  
- **Flow en ervaring voor de gebruiker**  
- **Herbruikbaarheid van data**  
- **Simpliciteit**

---

## ⚖️ Vergelijking van beide opties

### 🅰 Losse componenten / losse views

**Voordelen**
- Kleinere bestanden  
- Helder per component gescheiden  
- Makkelijk herbruikbaar  

**Nadelen**
- Data moet vaker opnieuw geladen worden  
- Elke pagina moet los laden
- Layout verschilt sneller per onderdeel  
- Overgangen zijn minder vloeiend  
- Alle state moet gedeeld worden via stores of props → meer complexiteit

---

### 🅱 Eén component met slides

**Voordelen**
- **Alle data blijft in memory**  
- **Vloeiende overgangen** tussen slides  
- Dashboard voelt als een verhaal  
- Perfect voor scenario’s waar je elke keer door wil naar de volgende visualisatie  
- Minder state-management nodig

**Nadelen**
- Component kan groter worden, maar heb ik proberen op te lossen door de grafieken in componenten te zetten
- Je moet navigatiesturing zelf maken niet simpele  `<a>` tags

---

## 📊 Samenvattende vergelijking

| Aspect                | Losse componenten | 1 Component + slides |
|----------------------|------------------|----------------------|
| Data behouden        | ❌ Vaak opnieuw laden | ➕ Blijft actief       |
| Flow / ervaring      | ❌ losse pagina's   | ➕ Doorlopend verhaal |
| Snelheid          | ❌ Meer laden      | ➕ Minder overhead     |
| Layout               | ❌ Verspringt       | ➕ Volledig consistent |
| State-management     | ❌ Stores/props     | ➕ Interne state       |
| Geschikt voor storytelling | ❌ Niet echt | ➕ Ja, perfect |

---

## ✅ Conclusie

Ik heb gekozen voor **één component met meerdere slides** omdat deze aanpak het beste past bij:

- De doorlopende **dashboard-flow**  
- Het feit dat bijna alle data **hergebruikt** kan worden
- Het belang van een **snelle, soepele ervaring**  
- Een **visueel consistent** ontwerp  
- **Simplistisch**  

Door alles binnen één component te houden voelen de slides als hoofdstukken van dezelfde presentatie.  
Dat maakt de ervaring makkelijker, rustiger en sneller — precies wat een dashboard nodig heeft.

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
- De data kan nog meer hergebruikt worden

### 🎯 Wat ik heb geleerd
Deze keuze heeft mij geholpen om bewust na te denken over:

- Hoe je UI-structuur impact heeft op gebruikservaring  
- Hoe je data tussen verschillende visualisaties logisch kunt hergebruiken  
- Hoe je ontwerp en techniek samenkomen in een flow

Uiteindelijk bleek één slide-component niet alleen de meest logische optie,  
maar ook de optie die het dashboard technisch en visueel het sterkst maakte.