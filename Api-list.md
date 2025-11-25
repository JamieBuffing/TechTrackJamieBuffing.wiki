# Steam API Overzicht – Inclusief Standaard URLs

Voor dit project zijn drie verschillende Steam API’s gebruikt. Hieronder staan ze duidelijk uitgelegd inclusief de standaard endpoints/urls die vaak gebruikt worden.

---

## 🔵 1. **Steam Web API (api.steampowered.com)**  
**Vereist een persoonlijke API Key**

Base URL:  
```
https://api.steampowered.com/
```

Veelgebruikte endpoints:
```
ISteamUser/GetPlayerSummaries/v2/
ISteamUser/GetFriendList/v1/
IPlayerService/GetOwnedGames/v1/
ISteamUserStats/GetPlayerAchievements/v1/
ISteamUserStats/GetSchemaForGame/v2/
```

Voorbeeld compleet endpoint:
```
https://api.steampowered.com/IPlayerService/GetOwnedGames/v1/?key=YOUR_API_KEY&steamid=STEAMID&include_appinfo=true
```

---

## 🟢 2. **Steam Store API (store.steampowered.com/api)**  
**Openbaar, maar gelimiteerd (soms rate limits)**

Base URL:
```
https://store.steampowered.com/api/
```

Veelgebruikte endpoints:
```
appdetails?appids=APPID
```

Voorbeeld compleet endpoint:
```
https://store.steampowered.com/api/appdetails?appids=APPID
```

---

## 🟣 3. **Steam CDN – Afbeeldingen en statische content**  
**Openbaar, geen duidelijke limieten**

Base URL:
```
https://shared.akamai.steamstatic.com/
```

Veelgebruikte paden:
```
store_item_assets/steam/apps/${appid}/capsule_184x69.jpg
```

Voorbeeld compleet URL:
```
https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/${appid}/capsule_184x69.jpg
```
![Assetto Corsa](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/244210/capsule_184x69.jpg)
---

## 📁 Toelichting  
- **api.steampowered.com** → gebruikersdata, achievements, games (API key verplicht)  
- **store.steampowered.com/api** → game details vanuit de Store (openbaar)  
- **steamstatic.com** → afbeeldingen 

## 🔍 Validiteit van de data

Bij het werken met de Steam Web API merkte ik dat de validiteit van de data niet altijd gegarandeerd is. De API levert wel actuele en officiële informatie, maar er zitten een aantal beperkingen en onzekerheden aan vast die invloed hebben op de betrouwbaarheid van mijn visualisaties.

### 1. Publieke versus privéprofielen
De grootste beperking is dat de API **geen data teruggeeft wanneer een gebruiker (gedeeltelijk) privé staat**.  
In dat geval ontbreken:
- speeltijdgegevens  
- achievements  
- genres  
- vriendenstatistieken  

Dit betekent dat de volledigheid van mijn dataset afhankelijk is van de privacy-instellingen van de gebruiker. Bij sommige testaccounts merkte ik dat delen van de data incompleet waren, wat directe impact heeft op de analyse.

### 2. Inconsistenties tussen API-endpoints
De Steam API bestaat uit meerdere losse diensten (ISteamUser, ISteamUserStats, ISteamApps enz.). Deze leveren soms data die:
- verschillende datavelden gebruiken voor dezelfde informatie  
- ontbrekende of lege velden bevatten  
- niet synchroon zijn met elkaar (bijv. achievements die bestaan maar geen beschrijving hebben)

Voor mijn “Top Games”, “Genre”, en “Achievements” moest ik soms data van verschillende endpoints combineren, waarbij kleine verschillen in structuur problemen konden geven. Daarom heb ik zelf een processing-laag toegevoegd om inconsistenties op te vangen.

### 3. Verouderde of incomplete gegevens
Sommige games geven hun achievements niet (meer) door via de API, of hebben geen correcte schema-informatie in **GetSchemaForGame**.  
Ook komt het voor dat:
- afbeeldingen niet bestaan (404)  
- statische metadata (zoals genre) niet door Steam wordt beheerd  
- third-party tags soms ontbreken

Dit kan ervoor zorgen dat visualisaties minder compleet lijken dan in werkelijkheid.

### 4. Geen officiële guarantees
Steam geeft **geen garanties over stabiliteit, uptime, rate limits of datakwaliteit**.  
Hoewel de API in de praktijk goed werkt, blijft er een risico:
- dat endpoints tijdelijk niet functioneren  
- dat data langzaam wordt geüpdatet  
- dat bepaalde gegevens achterlopen op de actuele staat van een game

### 5. Impact op mijn narratief
Deze onzekerheden betekenen dat mijn dashboard afhankelijk is van:
- het gekozen Steam-account  
- de volledigheid van de game-metadata  
- de beschikbaarheid van achievement-data voor specifieke games

Daarom toon ik duidelijke foutmeldingen, gebruik ik loading states en leg ik in de wiki uit dat de gebruiker **een volledig openbaar Steam-profiel** moet hebben voor de beste resultaten.

---

**Kortom:** de Steam API is een krachtige bron, maar niet 100% betrouwbaar.  
Door zelf data-validatie en fallback-controls toe te voegen heb ik ervoor gezorgd dat mijn dashboard toch stabiel, bruikbaar en begrijpelijk blijft.



## 🧱 Architectuur & datastromen

Om duidelijk te maken **waar de data vandaan komt** en **hoe de app is opgebouwd**, hieronder een visueel overzicht van de structuur.

---

### 🔗 Datastroom: van gebruiker tot Steam API

```text
  [ Gebruiker in browser ]
            │
            ▼
  Svelte pagina met slides
  (+page.svelte: slide 1 t/m 9)
            │
            ▼
   Allemaal een eigen API-endpoint (server)
   /api/profile
   /api/topGames
   /api/genres
   /api/achievements
   /api/friendsStats
   /api/hiddenGems
   /api/libraryValue
   /api/ownedGamesSimple
            │
            ▼
   🔧 steamApi helper (steamApi.js)
   - bouwt URLs
   - voegt API key toe
   - handelt errors af
            │
            ▼
   🌐 Externe APIs
   - https://api.steampowered.com      (Steam Web API)
   - https://store.steampowered.com/api (Steam Store API)
   - https://shared.akamai.steamstatic.com (afbeeldingen/icons)
```

## 📁 Basisstructuur van de app

```text
TechTrackJamieBuffing/
├─ .env                      ← STEAM_API_KEY, DEFAULT_STEAM_ID
├─ package.json              ← dependencies & scripts
├─ package-lock.json
├─ svelte.config.js
├─ vite.config.js
├─ src/
│  ├─ app.html               ← HTML-template voor Svelte
│  ├─ lib/
│  │  ├─ assets/
│  │  │  └─ steam.png        ← logo/beeldmateriaal
│  │  ├─ slides/
│  │  │  ├─ slide1.svelte    ← slide 1: profiel / overview
│  │  │  ├─ slide2.svelte    ← slide 2: top games
│  │  │  ├─ slide3.svelte    ← slide 3: genres
│  │  │  ├─ slide4.svelte    ← slide 4: achievements
│  │  │  ├─ slide5.svelte    ← slide 5: friends stats
│  │  │  ├─ slide6.svelte    ← slide 6: achievements deep dive
│  │  │  ├─ slide7.svelte    ← slide 7: hidden gems
│  │  │  ├─ slide8.svelte    ← slide 8: library value
│  │  │  └─ slide9.svelte    ← slide 9: owned games
│  │  ├─ components/
│  │  │  ├─ slide2.1.svelte  ← subcomponenten voor slides
│  │  │  ├─ slide2.2.svelte
│  │  │  ├─ slide3.1.svelte
│  │  │  ├─ slide4.1.svelte
│  │  │  ├─ slide5.1.svelte
│  │  │  ├─ slide6.1.svelte
│  │  │  ├─ slide7.1.svelte
│  │  │  ├─ slide8.1.svelte
│  │  │  └─ slide9.1.svelte
│  │  ├─ server/
│  │  │  └─ steamApi.js      ← alle calls naar de Steam API
│  │  ├─ presetSteamIds.js   ← lijst met voorbeeld-accounts
│  │  └─ slideCache.js       ← caching van data per slide
│  ├─ routes/
│  │  ├─ +layout.svelte      ← basislayout voor alle slides
│  │  ├─ +layout.server.js   ← server-side layout logic (bijv. sessie)
│  │  ├─ +page.svelte        ← hoofd-dashboard (navigatie tussen slides)
│  │  ├─ +page.js            ← laadt data aan de clientkant (indien nodig)
│  │  ├─ api/                ← eigen API-laag
│  │  │  ├─ profile/+server.js          ← /api/profile
│  │  │  ├─ topGames/+server.js         ← /api/topGames
│  │  │  ├─ genres/+server.js           ← /api/genres
│  │  │  ├─ achievements/+server.js     ← /api/achievements
│  │  │  ├─ friendsStats/+server.js     ← /api/friendsStats
│  │  │  ├─ hiddenGems/+server.js       ← /api/hiddenGems
│  │  │  ├─ libraryValue/+server.js     ← /api/libraryValue
│  │  │  └─ ownedGamesSimple/+server.js ← /api/ownedGamesSimple
│  │  ├─ auth/
│  │  │  └─ steam/
│  │  │     ├─ +server.js               ← Steam login
│  │  │     ├─ logout/+server.js        ← Steam logout
│  │  │     └─ return/+server.js        ← Steam callback / return
│  └─ style/
│     └─ global.css           ← globale styling + theming
|
├─ TechTrackJamieBuffing.wiki/ ← documentatie (GitHub Wiki)
│  ├─ .git/                   ← aparte Git repo voor de wiki
│  ├─ Api-list.md
│  ├─ Coding-standards.md
│  ├─ Gebruik-van-AI.md
│  ├─ Het-werken-met-de-data.md
│  ├─ Home.md
│  ├─ Niet-mijn-code.md
│  ├─ Onderzoek.md
│  ├─ Uitgelichte-ontwerpkeuze.md
│  ├─ _Footer.md
│  └─ _Sidebar.md
```

## 📁 Volledige projectstructuur

```text
TechTrackJamieBuffing/
├─ .env
├─ .git/                      ← Git metadata
├─ .gitignore
├─ .npmrc
├─ .svelte-kit/               ← SvelteKit build/cache bestanden
├─ .vercel/                   ← Vercel config & deploy info
├─ README.md
├─ TechTrackJamieBuffing.wiki/
│  ├─ .git/                   ← aparte Git repo voor de wiki
│  ├─ Api-list.md
│  ├─ Coding-standards.md
│  ├─ Gebruik-van-AI.md
│  ├─ Het-werken-met-de-data.md
│  ├─ Home.md
│  ├─ Niet-mijn-code.md
│  ├─ Onderzoek.md
│  ├─ Uitgelichte-ontwerpkeuze.md
│  ├─ _Footer.md
│  └─ _Sidebar.md
├─ jsconfig.json
├─ node_modules/              ← alle npm dependencies
├─ package-lock.json
├─ package.json
├─ src/
│  ├─ app.html
│  ├─ lib/
│  │  ├─ assets/
│  │  │  └─ steam.png
│  │  ├─ components/
│  │  │  ├─ slide2.1.svelte
│  │  │  ├─ slide2.2.svelte
│  │  │  ├─ slide3.1.svelte
│  │  │  ├─ slide4.1.svelte
│  │  │  ├─ slide5.1.svelte
│  │  │  ├─ slide6.1.svelte
│  │  │  ├─ slide7.1.svelte
│  │  │  ├─ slide8.1.svelte
│  │  │  └─ slide9.1.svelte
│  │  ├─ presetSteamIds.js
│  │  ├─ server/
│  │  │  └─ steamApi.js       ← centrale helper voor Steam API calls
│  │  ├─ slideCache.js
│  │  └─ slides/
│  │     ├─ slide1.svelte
│  │     ├─ slide2.svelte
│  │     ├─ slide3.svelte
│  │     ├─ slide4.svelte
│  │     ├─ slide5.svelte
│  │     ├─ slide6.svelte
│  │     ├─ slide7.svelte
│  │     ├─ slide8.svelte
│  │     └─ slide9.svelte
│  ├─ routes/
│  │  ├─ +layout.server.js
│  │  ├─ +layout.svelte
│  │  ├─ +page.js
│  │  ├─ +page.svelte         ← hoofd-dashboard met alle slides
│  │  ├─ api/
│  │  │  ├─ achievements/
│  │  │  │  └─ +server.js     ← /api/achievements
│  │  │  ├─ friendsStats/
│  │  │  │  └─ +server.js     ← /api/friends-stats
│  │  │  ├─ genres/
│  │  │  │  └─ +server.js     ← /api/genres
│  │  │  ├─ hiddenGems/
│  │  │  │  └─ +server.js     ← /api/hidden-gems
│  │  │  ├─ libraryValue/
│  │  │  │  └─ +server.js     ← /api/library-value
│  │  │  ├─ ownedGamesSimple/
│  │  │  │  └─ +server.js     ← /api/owned-games-simple
│  │  │  ├─ profile/
│  │  │  │  └─ +server.js     ← /api/profile
│  │  │  └─ topGames/
│  │  │     └─ +server.js     ← /api/top-games
│  │  ├─ auth/
│  │  │  └─ steam/
│  │  │     ├─ +server.js     ← /auth/steam (login)
│  │  │     ├─ logout/
│  │  │     │  └─ +server.js  ← /auth/steam/logout
│  │  │     └─ return/
│  │  │        └─ +server.js  ← /auth/steam/return (callback)
│  └─ style/
│     └─ global.css           ← globale styling
├─ static/
│  └─ robots.txt
├─ svelte.config.js
└─ vite.config.js
```