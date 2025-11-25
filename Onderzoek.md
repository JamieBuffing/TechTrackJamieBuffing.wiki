# Onderzoek

Deze pagina bevat mijn onderzoek naar de belangrijkste technologieën en keuzes binnen het project.  
Ik heb hierbij gekeken naar: **D3**, **Svelte**, en de **huisstijl + ontwerprichtlijnen** van de opleiding.

---

## 📊 D3 – Data‑visualisatie onderzoek

D3.js is een krachtige data‑visuele JavaScript‑library waarmee je volledige controle hebt over schaalverdelingen, assen, SVG‑rendering en animaties.

### ✔ Wat kan ik met D3?
- Flexibele en krachtige data‑visualisaties  
- Volledige controle over SVG/Canvas  
- Veel documentatie en voorbeelden  
- Perfect voor radial charts, progress-indicators en filtering

### ❗ Waar liep ik tegenaan
- Steile leercurve
- Combineert DOM‑manipulatie met data‑logica

### 🔍 Wat ik onderzocht
- Hoe D3 schaalverdelingen werkt  
- Hoe D3 radial progress kan tekenen  
- Hoe je data bindt en updates / transitions uitvoert  
- Integratie van D3 binnen Svelte zonder re-renders te breken
- En nog veel meer tijdens het werken  

---

## 🔧 Svelte – Framework onderzoek

Svelte compileert componenten naar efficiënt, framework‑loos JavaScript.  
Dit maakt het extreem snel en erg prettig om mee te werken.

### ✔ Waarom Svelte?
- Super snelle reactiviteit zonder virtual DOM  
- Minder code → overzichtelijkere componenten  
- Perfect voor interactieve dashboards  
- Bindings & stores zijn eenvoudig en direct

### ❗ Nadelen
- Kleinere community dan React  
- Minder plug‑and‑play libraries  
- Sommige documentatie is verspreid

### 🔍 Wat ik onderzocht
- Hoe Svelte reactivity werkt (`$:` statements, stores)  
- Hoe props en state het beste worden gebruikt  
- Hoe component-communicatie werkt  
- Hoe je externe libraries zoals D3 veilig integreert  

---

## 🎨 Huisstijl & ontwerp – Onderzoek

Voor het project heb ik gekeken naar de ontwerp-richtlijnen van de opleiding:

### ✔ Elementen die ik onderzocht
- Typografie, spacing, hiërarchie  
- Kleurgebruik en toegankelijkheid  
- Opbouw van UI‑patronen  
- Consistente component‑structuur  
- Responsive grid-indeling

### 🔍 Belangrijke keuzes
- Donkere UI in lijn met “dashboardstijl”  
- Zachte afgeronde randen voor moderne look  
- Systeemkleuraccenten (blauw/paars)  
- Veel visuele feedback (hover, active)  

### 🟩 Kleuren
- **Kleur 1 — `#171a21`**  
<img width="200" height="15" alt="Kleur 1" src="https://github.com/user-attachments/assets/49feab46-309d-4f90-9e43-600623d7b604" />


- **Kleur 2 — `#66c0f4`**  
<img width="200" height="15" alt="Kleur 2" src="https://github.com/user-attachments/assets/968f0804-b722-496a-a9ce-9dc7ce003655" />


- **Kleur 3 — `#1b2838`**  
<img width="200" height="15" alt="Kleur 3" src="https://github.com/user-attachments/assets/95e548f6-ce46-4a2e-8f46-10b1eadf3b39" />


- **Kleur 4 — `#2a475e`**  
<img width="200" height="15" alt="Kleur 4" src="https://github.com/user-attachments/assets/912d368a-e246-4afc-9c63-da2f252e369e" />


- **Kleur 5 — `#c7d5e0`**  
<img width="200" height="15" alt="Kleur 5" src="https://github.com/user-attachments/assets/722e6efa-d61d-42a4-9586-bd8dac986a3a" />

***
## 🧪 User testing
Tijdens de les van 17-11 hebben we het de volgende user test gedaan.<br>
<table>
  <tr>
    <th>David</th>
    <th>Fayaaz</th>
  </tr>

  <tr>
    <td>
      <img width="100%" height="auto" alt="userTestDavid-1"
        src="https://github.com/user-attachments/assets/9b8c701c-911d-4ddb-9c27-22243e2a5e44" />
    </td>
    <td>
      <img width="100%" height="auto" alt="userTestFayaaz-1"
        src="https://github.com/user-attachments/assets/ad0e6911-ecbb-4383-af04-4037cb79d917" />
    </td>
  </tr>

  <tr>
    <td>
      <a href="https://github.com/user-attachments/files/23607999/userTestDavid.pdf">
        userTestDavid.pdf
      </a>
    </td>
    <td>
      <a href="https://github.com/user-attachments/files/23608000/userTestFayaaz.pdf">
        userTestFayaaz.pdf
      </a>
    </td>
  </tr>

  <tr>
    <th colspan="2" align="center">Wat viel je op?</th>
  </tr>

  <tr>
    <td>Als je account prive staat of deels dan werkt veel niet.</td>
    <td>Op slide 3 moet je helemaal van de categorie af om te volgende te kunnen bekijken met de tooltips</td>
  </tr>

  <tr>
    <th colspan="2" align="center">Wat neem je mee?</th>
  </tr>

  <tr>
    <td>Zorgen dat het bekend is bij de gebruikers dat het account public moet zijn om mijn app te gebruiken</td>
    <td>Tooltips misschien aanpassen</td>
  </tr>
</table>

***
## 🧩 Code review
Tijdens de les van 19-11 hebben we het de volgende code review gedaan.<br>
<table>
  <tr>
    <th colspan="2" align="center">Code review</th>
  </tr>
  <tr>
    <td>
<img width="100%" height="auto" alt="TT202526-Peer feedback - Google Documenten-1" src="https://github.com/user-attachments/assets/ebd69ca9-305c-4647-8d74-ac0f16471fa3" />
</td>
<td>
<img width="100%" height="auto" alt="TT202526-Peer feedback - Google Documenten-2" src="https://github.com/user-attachments/assets/77f991e5-f6ea-409f-b66b-6cdb0fcf1306" />
</td>    
  </tr>
  <tr>
    <td colspan="2" align="center">
      <a href="https://github.com/user-attachments/files/23630302/TT202526-Peer.feedback.-.Google.Documenten.pdf">
        codeReviewFayaaz.pdf
      </a>
    </td>
  </tr>
  <tr>
    <th colspan="2" align="center">Bevindingen</th>
  </tr>
  <tr>
    <td>Is alle code geschreven in ES6, d3 en Svelte?</td>
    <td>Jazeker, alle code is logisch opgebouwd en gesorteerd voor overzichtelijkheid.</td>
  </tr>
  <tr>
    <td>Respecteert de code onze conventies? (named functions of arrow functions, vormgeving in css, of, bij data dependency, in d3)</td>
    <td>Ja heel veel respect.</td>
  </tr>
  <tr>
    <td>Wordt de code toegelicht door middel van comments?</td>
    <td>Ja, de code wordt netjes per line uitgelegd door middel van comments.</td>
  </tr>
  <tr>
    <td>Hoe is de kwaliteit van de naamgeving van variabelen en functies, is het duidelijk wat hun rol is in de code?</td>
    <td>Top, ik ben een fan van _ :) kies alleen wel een schrijfWijze. 🙂</td>
  </tr>
  <tr>
    <td>Kan reviewer in de code vinden:<br>
      - Data fetching<br>
      - Hoe de UI wordt opgebouwd<br>
      - Hoe de charts worden opgebouwd?
</td>
    <td>
      Data fetching gevonden, alles netjes per file per fetch.<br>
      UI d.m.v. hoofdlayout (slide), content kwam uit component.<br>
      Met d3 netjes en overzichtelijk, inclusief SVG-verwerking.
    </td>
  </tr>
  <tr>
    <td>Zou de reviewer bereid zijn om de verantwoordelijkheid over dit project over te nemen in geval van nood?</td>
    <td>Ja maar liever niet, de code is voor mij te uitgebreid.</td>
  </tr>
  <tr>
    <td>Heeft reviewer tips over de code?</td>
    <td>Kijk voor extra comments bij je fetch, omdat daar veel moeilijke dingen gebeuren.</td>
  </tr>
</table>


---

## 🧪 Testproces & bevindingen

Tijdens dit project heb ik twee belangrijke testmomenten uitgevoerd:  
een **user test** en een **code review**. Beide momenten hebben mij geholpen om mijn ontwerp én code verder te verbeteren.

---

## 👥 User test — 17 november

Tijdens deze test heb ik twee gebruikers (David en Fayaaz) mijn dashboard laten uitproberen.  
Ik keek daarbij vooral naar **bruikbaarheid**, **interactie** en **begrijpelijkheid** van de interface.

### Wat viel op?
- Als een Steam-account (deels) privé staat, werkt een groot deel van mijn dashboard niet.  
  Dit is een belangrijke beperking waar ik vooraf niet genoeg bij had stilgestaan.
- Op slide 3 bleken de **tooltips** niet prettig te werken; gebruikers moesten weg van de categorie om de volgende tooltip te zien.

### Wat neem ik mee?
- Ik moet duidelijk communiceren dat gebruikers een **public Steam-account** nodig hebben om mijn dashboard te gebruiken.
- De tooltips op slide 3 moeten gebruiksvriendelijker worden: beter gepositioneerd of anders geactiveerd.

Deze test gaf mij waardevolle inzichten in hoe een gebruiker écht met mijn ontwerp omgaat.

---

## 🧩 Code review — 19 november

In de code review heb ik mijn project laten beoordelen door een medestudent (Fayaaz).  
Hier lag de focus op **codekwaliteit**, **conventies**, **structuur**, en **begrijpelijkheid**.

### Belangrijkste feedback
- Mijn code is geschreven in **ES6**, **D3**, en **Svelte** en is logisch opgebouwd.  
- De reviewer gaf aan dat mijn naamgeving duidelijk was, al was er een kleine opmerking om één consistente schrijfwijze te kiezen.
- Hij kon goed terugvinden hoe de data werd opgehaald, hoe de UI was opgebouwd en hoe de charts in D3 tot stand kwamen.
- De D3-implementatie werd omschreven als “netjes en overzichtelijk, inclusief SVG-verwerking”.

### Tips die ik heb meegekregen
- Bij de fetch-logica gebeurt veel complexe data-verwerking.  
  Hier mag ik nog **extra comments** plaatsen om het voor anderen (en mezelf!) nog duidelijker te maken.

De review bevestigde dat mijn code technisch goed in elkaar zit, maar dat extra documentatie het nóg sterker maakt.

---

## 📝 Reflectie

De combinatie van deze twee testen heeft mij enorm geholpen om mijn project beter te maken:  
de **user test** liet zien waar gebruikers vastlopen, en de **code review** hielp mij mijn code kwalitatief verder te verbeteren.  
Samen zorgden ze ervoor dat mijn dashboard niet alleen werkt zoals bedoeld, maar ook prettig te gebruiken en goed te onderhouden is.

---

## 📌 Conclusie

Door mijn onderzoek naar *Svelte*, *D3* en de huisstijlrichtlijnen heb ik een stevige basis gelegd voor een dashboard dat zowel technisch als visueel klopt.  
D3 gaf mij de vrijheid om mijn visualisaties precies zo te ontwerpen als ik wilde, terwijl Svelte zorgde voor een snelle, overzichtelijke en prettige manier van werken.  
Die combinatie voelde voor mij uiteindelijk heel logisch: D3 voor de creativiteit en controle, Svelte voor de efficiëntie en helderheid.

De twee testen die ik heb uitgevoerd hebben deze basis alleen maar sterker gemaakt.  
Tijdens de **user test** leerde ik vooral hoe echte gebruikers door mijn dashboard navigeren.  
Ik kwam erachter dat een (deels) privé Steam-account veel onderdelen kan blokkeren, iets wat ik voortaan duidelijk moet communiceren.  
Ook ontdekte ik dat sommige interacties — zoals de tooltips op slide 3 — niet zo intuïtief waren als ik dacht.  
Dat zijn inzichten die ik anders nooit had gehad zonder deze test.

De **code review** gaf mij juist technisch waardevolle feedback.  
Mijn reviewer kon mijn data-flow, UI-opbouw en D3-visualisaties goed vinden en begrijpen.  
Hij noemde de structuur logisch en netjes, en bevestigde dat mijn naamgeving en componentorganisatie op orde zijn.  
Een belangrijke tip was om meer comments toe te voegen bij de fetch-logica, omdat daar de meeste complexiteit zit — iets waar ik direct mee aan de slag ben gegaan.

Samen hebben deze onderzoeken, testen en reviews ervoor gezorgd dat mijn dashboard niet alleen werkt zoals bedoeld,  
maar ook **duidelijk, onderhoudbaar, gebruiksvriendelijk en echt “mijn eigen ontwerp”** is geworden.  
Ik ben door dit proces veel bewuster gaan nadenken over keuzes in code, ontwerp en data-gebruik, en dat heeft het project zichtbaar sterker gemaakt.
