# Datastroom per slide – Steam Story Dashboard

Dit document beschrijft per slide welke data wordt opgehaald, hoe de ruwe JSON eruitziet, welke bewerkingen er op de data gebeuren en in welke vorm de data uiteindelijk in de Svelte-componenten gebruikt wordt.

De slides zijn de bestanden in `src/lib/slides/slide1.svelte` t/m `slide9.svelte`.  
De backend-API’s zijn de SvelteKit routes in `src/routes/api/*/+server.js`, die weer gebruikmaken van helperfuncties in `src/lib/server/steamApi.js`.

---

## Slide 1 – Welkom / Steam-profielcontrole

### 1. API route(s)

**Frontend → backend**

- `GET /api/profile?steamid={steamId}`  
  Aangeroepen in `slide1.svelte` in `startStory()` om te controleren of het geselecteerde Steam-profiel openbaar is.

**Backend → externe API**

In `/api/profile/+server.js`:

- `resolveSteamId(url)` bepaalt het SteamID (queryparam of `DEFAULT_STEAM_ID`).
- `getPlayerSummaries(fetch, [steamid])` roept de officiële Steam Web API aan:

```txt
GET https://api.steampowered.com/ISteamUser/GetPlayerSummaries/v2/
    ?key={STEAM_API_KEY}
    &steamids={steamid}
```

### 2. Ruwe data (voorbeeld response van `/api/profile`)

De backend geeft direct de data van Steam terug in het veld `player`:

```json
{
  "steamid": "76561198413110180",
  "player": {
    "steamid": "76561198413110180",
    "communityvisibilitystate": 3,
    "profilestate": 1,
    "personaname": "JamieB2005",
    "profileurl": "https://steamcommunity.com/id/JamiebB2005/",
    "avatar": "https://avatars.steamstatic.com/983dc123272af727058e070d3896ed6e890b4275.jpg",
    "avatarmedium": "https://avatars.steamstatic.com/983dc123272af727058e070d3896ed6e890b4275_medium.jpg",
    "avatarfull": "https://avatars.steamstatic.com/983dc123272af727058e070d3896ed6e890b4275_full.jpg",
    "avatarhash": "983dc123272af727058e070d3896ed6e890b4275",
    "lastlogoff": 1763896933,
    "personastate": 0,
    "realname": "Jamie Buffing",
    "primaryclanid": "103582791429521408",
    "timecreated": 1502992988,
    "personastateflags": 0,
    "loccountrycode": "NL",
    "locstatecode": "07",
    "loccityid": 29907
  }
}
```

### 3. Bewerking van de data (frontend)

In `slide1.svelte`:

- Er wordt **alleen gecontroleerd** of het profiel zichtbaar is:
  - `const player = data?.player;`
  - `const visibility = player?.communityvisibilitystate;`
  - Als `visibility !== 3` → foutmelding (`profileError`) en de gebruiker kan niet door.
- Als het profiel wél openbaar is, wordt:
  - `loadingProfile` op `false` gezet,
  - `profileError` leeg gelaten,
  - `dispatch('start')` aangeroepen zodat de Story naar de volgende slide kan gaan.
- De overige profielvelden (naam, avatar, locatie, enz.) worden op deze slide **niet** verder gebruikt.

### 4. Eindresultaat (zoals de slide het gebruikt)

Op het moment dat de slide klaar is met laden, is de “gebruikte data” vooral:

```json
{
  "steamId": "76561198413110180",
  "profileIsPublic": true
}
```

Alles wat de gebruiker verder meeneemt naar de volgende slides is in de praktijk alleen het gekozen `steamId`.

---

## Slide 2 – Top 5 meest gespeelde games

### 1. API route(s)

**Frontend → backend**

- `GET /api/topGames?steamid={steamId}`  
  Aangeroepen in `slide2.svelte` in `loadTopGames()`.

**Backend → externe API**

In `/api/topGames/+server.js`:

- `getOwnedGames(fetch, steamid, { includeAppInfo: true })` doet een call naar:

```txt
GET https://api.steampowered.com/IPlayerService/GetOwnedGames/v1/
    ?key={STEAM_API_KEY}
    &steamid={steamid}
    &include_appinfo=1
    &include_played_free_games=1
```

### 2. Ruwe data (voorbeeld response van `/api/topGames`)

De backend sorteert alle games op `playtime_forever` en pakt de top 5.  
Per game wordt een compact object gemaakt:

```json
{
  "steamid": "76561198413110180",
  "topGames": [
    {
      "appid": 284160,
      "name": "BeamNG.drive",
      "minutes": 8231,
      "hours": 137.2,
      "value": 137.2
    },
    {
      "appid": 500,
      "name": "Left 4 Dead",
      "minutes": 1139,
      "hours": 19.0,
      "value": 19.0
    },
    {
      "appid": 3058630,
      "name": "Assetto Corsa EVO",
      "minutes": 297,
      "hours": 5.0,
      "value": 5.0
    },
    {
      "appid": 244210,
      "name": "Assetto Corsa",
      "minutes": 240,
      "hours": 4.0,
      "value": 4.0
    },
    {
      "appid": 250820,
      "name": "SteamVR",
      "minutes": 120,
      "hours": 2.0,
      "value": 2.0
    }
  ]
}
```

### 3. Bewerking van de data (frontend)

In `slide2.svelte`:

- De response wordt gelezen als:

  ```js
  const json = await res.json();
  topGames = json.topGames || [];
  ```

- Er worden verder **geen extra transformaties** gedaan in deze slide:
  - de array `topGames` wordt 1-op-1 doorgegeven aan:
    - `<TopGamesDonutChart data={topGames} />`
    - `<TopGamesBarChart data={topGames} />`
- De caching gebeurt op SteamID-niveau:

  ```js
  cache.set(steamId, { topGames, error });
  ```

### 4. Eindresultaat (zoals de slide het gebruikt)

De slide gebruikt `topGames` direct voor beide grafieken:

```json
{
  "topGames": [
    {
      "appid": 284160,
      "name": "BeamNG.drive",
      "hours": 137.2,
      "value": 137.2
    },
    {
      "appid": 500,
      "name": "Left 4 Dead",
      "hours": 19.0,
      "value": 19.0
    },
    {
      "appid": 3058630,
      "name": "Assetto Corsa EVO",
      "hours": 5.0,
      "value": 5.0
    }
  ]
}
```

De D3-componenten gebruiken `value` als numerieke waarde voor de donut/barchart.

---

## Slide 3 – Genre / categorie verdeling

### 1. API route(s)

**Frontend → backend**

- `GET /api/genres?steamid={steamId}`  
  Aangeroepen in `slide3.svelte` in `loadGenres()`.

**Backend → externe API’s**

In `/api/genres/+server.js`:

- `getOwnedGames(fetch, steamid, { includeAppInfo: true })`  
  → Steam Web API `GetOwnedGames`.
- Voor elke gespeelde game:
  - `getStoreDetails(fetch, appid, { includePrice: false, includeGenres: true })`  
    → Steam Store API:

```txt
GET https://store.steampowered.com/api/appdetails
    ?appids={appid}
    &cc=nl
    &filters=genres
```

### 2. Ruwe data (voorbeeld response van `/api/genres`)

De backend groepeert speeltijd per hoofdgenre (`primaryGenre`) en bouwt een lijst:

```json
{
  "steamid": "76561198413110180",
  "genres": [
    {
      "genre": "Racing",
      "hours": 210.5,
      "percentage": 48.3,
      "games": [
        {
          "appid": 244210,
          "name": "Assetto Corsa",
          "hours": 56.7
        },
        {
          "appid": 3058630,
          "name": "Assetto Corsa EVO",
          "hours": 12.4
        },
        {
          "appid": 3917090,
          "name": "Assetto Corsa Rally",
          "hours": 4.2
        }
      ]
    },
    {
      "genre": "Simulation",
      "hours": 145.8,
      "percentage": 33.5,
      "games": [
        {
          "appid": 284160,
          "name": "BeamNG.drive",
          "hours": 120.0
        },
        {
          "appid": 250820,
          "name": "SteamVR",
          "hours": 10.5
        }
      ]
    },
    {
      "genre": "Overige",
      "hours": 79.1,
      "percentage": 18.2,
      "games": [
        {
          "appid": 500,
          "name": "Left 4 Dead",
          "hours": 19.0
        }
      ]
    }
  ]
}
```

### 3. Bewerking van de data (frontend)

In `slide3.svelte`:

- De data wordt ingeladen als:

  ```js
  const json = await res.json();
  if (!res.ok || json.error) {
    error = json.error || 'Kon genres niet laden.';
  } else {
    genres = json.genres || [];
    if (!genres.length && json.message) {
      error = json.message;
    }
  }
  ```

- Er vindt **geen verdere transformatie** plaats; eventuele error-message uit de API wordt vertaald naar `error`.

### 4. Eindresultaat (zoals de slide het gebruikt)

De grafiekcomponent krijgt direct de genres-array:

```json
{
  "genres": [
    {
      "genre": "Racing",
      "hours": 210.5,
      "percentage": 48.3
    },
    {
      "genre": "Simulation",
      "hours": 145.8,
      "percentage": 33.5
    }
  ]
}
```

De component `GenreIconsChart` gebruikt daarnaast per genre ook de onderliggende `games[]` om tooltips/iconen in te vullen.

---

## Slide 4 – Achievement progress (per top 5 game)

### 1. API route(s)

**Frontend → backend**

- `GET /api/topGames?steamid={steamId}`  
  om de top 5 games te bepalen (zelfde endpoint als slide 2).
- `GET /api/achievements?steamid={steamId}&appid={selectedAppId}`  
  om voor een geselecteerde game alle achievements op te halen.

**Backend → externe API’s**

Voor `/api/achievements/+server.js`:

- `getSchemaForGame(fetch, appid)`:

```txt
GET https://api.steampowered.com/ISteamUserStats/GetSchemaForGame/v2/
    ?key={STEAM_API_KEY}
    &appid={appid}
```

- `getPlayerAchievements(fetch, steamid, appid)`:

```txt
GET https://api.steampowered.com/ISteamUserStats/GetPlayerAchievements/v1/
    ?key={STEAM_API_KEY}
    &steamid={steamid}
    &appid={appid}
```

### 2. Ruwe data (voorbeeld response van `/api/achievements`)

De backend combineert het schema met de status van de speler:

```json
{
  "steamid": "76561198413110180",
  "appid": 244210,
  "total": 300,
  "unlocked": 120,
  "percentage": 40.0,
  "achievements": [
    {
      "apiName": "AC_ONEHUNDRED",
      "displayName": "100Kmh",
      "description": "Obtained at 100 Km/h",
      "achieved": true,
      "hidden": false,
      "icon": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/apps/244210/bc4243e5f265a93da2100872e7add1c129eb5e3b.jpg",
      "icongray": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/apps/244210/cf64b1277022a1b0ef0ef079efd2c07a0c0b1bca.jpg",
      "unlocktime": 1509179378
    },
    {
      "apiName": "AC_TWOHUNDRED",
      "displayName": "200Kmh",
      "description": "Obtained at 200 Km/h",
      "achieved": true,
      "hidden": false,
      "icon": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/apps/244210/bc4243e5f265a93da2100872e7add1c129eb5e3b.jpg",
      "icongray": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/apps/244210/cf64b1277022a1b0ef0ef079efd2c07a0c0b1bca.jpg",
      "unlocktime": 1509179381
    },
    {
      "apiName": "AC_THREEHUNDRED",
      "displayName": "300Kmh",
      "description": "Obtained at 300 Km/h",
      "achieved": true,
      "hidden": false,
      "icon": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/apps/244210/bc4243e5f265a93da2100872e7add1c129eb5e3b.jpg",
      "icongray": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/apps/244210/cf64b1277022a1b0ef0ef079efd2c07a0c0b1bca.jpg",
      "unlocktime": 1509179395
    }
  ]
}
```

### 3. Bewerking van de data (frontend)

In `slide4.svelte`:

1. **Games laden**  
   - `GET /api/topGames` → `games = json.games || json.topGames || []`
   - Eerste game wordt automatisch geselecteerd:

     ```js
     selectedAppId = String(games[0].appid);
     selectedGameName = games[0].name;
     ```

2. **Achievements laden**  

   ```js
   const res = await fetch(
     `/api/achievements?steamid=${steamId}&appid=${selectedAppId}`
   );
   const json = await res.json();

   if (!res.ok) {
     achError = json.error || 'Kon achievements niet laden.';
   } else if (json.total === 0) {
     achError = json.message || 'Deze game heeft geen achievements.';
   } else {
     achData = json;
   }
   ```

3. **Afgeleide data in de slide**  

   - `achData.percentage` → invoer voor de radial progress bar.
   - `achData.unlocked` en `achData.total` → tekst onder de radial bar.
   - De lijst wordt opgesplitst:

     ```js
     $: unlocked = achData
       ? achData.achievements.filter((a) => a.achieved)
       : [];

     $: locked = achData
       ? achData.achievements.filter((a) => !a.achieved)
       : [];
     ```

### 4. Eindresultaat (zoals de slide het gebruikt)

Conceptueel eindmodel:

```json
{
  "selectedGame": {
    "appid": 244210,
    "name": "Assetto Corsa"
  },
  "achievementOverview": {
    "total": 300,
    "unlocked": 120,
    "percentage": 40.0
  },
  "unlockedAchievements": [
    {
      "apiName": "AC_ONEHUNDRED",
      "displayName": "100Kmh",
      "description": "Obtained at 100 Km/h",
      "unlocktime": 1509179378,
      "icon": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/apps/244210/bc4243e5f265a93da2100872e7add1c129eb5e3b.jpg"
    }
  ],
  "lockedAchievements": [
    {
      "apiName": "AC_TIMEATTACK_3",
      "displayName": "Time Attack Rookie",
      "description": "Obtained if the player completes 3 laps in Time Attack Mode",
      "unlocktime": null,
      "icon": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/apps/244210/cf64b1277022a1b0ef0ef079efd2c07a0c0b1bca.jpg"
    }
  ]
}
```

---

## Slide 5 – Vergelijk jezelf met je vrienden

### 1. API route(s)

**Frontend → backend**

- `GET /api/friendsStats?steamid={steamId}`  
  Aangeroepen in `slide5.svelte` in `loadFriendStats()`.

**Backend → externe API’s**

In `/api/friendsStats/+server.js`:

- `getFriendList(fetch, steamid)`:

```txt
GET https://api.steampowered.com/ISteamUser/GetFriendList/v1/
    ?key={STEAM_API_KEY}
    &steamid={steamid}
    &relationship=friend
```

- Voor speler + vrienden:
  - `getOwnedGames(fetch, steamid, { includeAppInfo: false, includePlayedFreeGames: true })`
  - `getPlayerSummaries(fetch, allIds)`:

```txt
GET https://api.steampowered.com/IPlayerService/GetOwnedGames/v1/ ...
GET https://api.steampowered.com/ISteamUser/GetPlayerSummaries/v2/ ...
```

### 2. Ruwe data (voorbeeld response van `/api/friendsStats`)

De backend berekent simpele stats per persoon:

```json
{
  "steamid": "76561198413110180",
  "friendsCount": 3,
  "players": [
    {
      "steamid": "76561198413110180",
      "personaname": "Jijzelf",
      "avatar": "https://avatars.steamstatic.com/youravatar_full.jpg",
      "totalGames": 140,
      "totalHours": 420.5,
      "recentHours": 12.3,
      "isSelf": true
    },
    {
      "steamid": "76561198000000001",
      "personaname": "Friend A",
      "avatar": "https://avatars.steamstatic.com/friendA_full.jpg",
      "totalGames": 200,
      "totalHours": 600.0,
      "recentHours": 25.0,
      "isSelf": false
    },
    {
      "steamid": "76561198000000002",
      "personaname": "Friend B",
      "avatar": "https://avatars.steamstatic.com/friendB_full.jpg",
      "totalGames": 80,
      "totalHours": 150.5,
      "recentHours": 3.7,
      "isSelf": false
    }
  ]
}
```

### 3. Bewerking van de data (frontend)

In `slide5.svelte`:

- Ruwe data:

  ```js
  const json = await res.json();
  players = json.players || [];
  friendsCount = json.friendsCount ?? players.length ?? 0;
  ```

- Afgeleide waardes:

  ```js
  $: you =
    players && players.find((p) => p.isSelf) ? players.find((p) => p.isSelf) : null;
  $: friends = players.filter((p) => !p.isSelf);
  ```

- `players` wordt doorgegeven aan `<FriendsScatterPlot data={players} />` voor de scatter-plot (bijv. totaal uren vs recente uren).

### 4. Eindresultaat (zoals de slide het gebruikt)

Conceptueel eindmodel:

```json
{
  "you": {
    "steamid": "76561198413110180",
    "personaname": "Jijzelf",
    "avatar": "https://avatars.steamstatic.com/youravatar_full.jpg",
    "totalHours": 420.5,
    "recentHours": 12.3
  },
  "friends": [
    {
      "steamid": "76561198000000001",
      "personaname": "Friend A",
      "avatar": "https://avatars.steamstatic.com/friendA_full.jpg",
      "totalHours": 600.0,
      "recentHours": 25.0
    }
  ],
  "scatterData": [
    {
      "steamid": "76561198413110180",
      "isSelf": true,
      "totalHours": 420.5,
      "recentHours": 12.3
    },
    {
      "steamid": "76561198000000001",
      "isSelf": false,
      "totalHours": 600.0,
      "recentHours": 25.0
    }
  ]
}
```

---

## Slide 6 – Achievement tijdlijn (per top game)

### 1. API route(s)

**Frontend → backend**

- `GET /api/topGames?steamid={steamId}`  
  om de top 5 games te bepalen.
- `GET /api/achievements?steamid={steamId}&appid={selectedAppId}`  
  zelfde endpoint als slide 4.

### 2. Ruwe data

De responses van `/api/topGames` en `/api/achievements` zijn identiek aan de voorbeelden bij slides 2 en 4.

Belangrijk veld voor deze slide is `achievements[].unlocktime`.

### 3. Bewerking van de data (frontend)

In `slide6.svelte`:

1. **Top games laden**

   ```js
   const res = await fetch(`/api/topGames?steamid=${steamId}`);
   const json = await res.json();
   games = json.topGames || [];
   ```

   Daarna:

   ```js
   if (games.length > 0) {
     selectedAppId = String(games[0].appid);
     selectedGameName = games[0].name;
     await loadAchievements();
   }
   ```

2. **Achievements laden**

   Zelfde patroon als slide 4, maar hier wordt de data aan een tijdlijn-component gegeven:

   ```js
   achData = json; // json is de volledige payload van /api/achievements
   ```

3. **Gebruik van de data**

   In de markup:

   ```svelte
   <AchievementTimelineChart
     data={achData.achievements}
     gameName={selectedGameName}
   />
   ```

   De chart verwacht een lijst van achievements met o.a. `displayName` en `unlocktime`.

### 4. Eindresultaat (zoals de slide het gebruikt)

Voor de tijdlijn:

```json
{
  "selectedGame": {
    "appid": 244210,
    "name": "Assetto Corsa"
  },
  "timeline": [
    {
      "apiName": "AC_ONEHUNDRED",
      "displayName": "100Kmh",
      "unlocktime": 1509179378,
      "achieved": true
    },
    {
      "apiName": "AC_TWOHUNDRED",
      "displayName": "200Kmh",
      "unlocktime": 1509179381,
      "achieved": true
    },
    {
      "apiName": "AC_THREEHUNDRED",
      "displayName": "300Kmh",
      "unlocktime": 1509179395,
      "achieved": true
    }
  ]
}
```

De component zet deze unlock-tijden om naar datums/posities op een tijdlijn.

---

## Slide 7 – Vergeten glory in je library (Hidden Gems)

### 1. API route(s)

**Frontend → backend**

- `GET /api/hiddenGems?steamid={steamId}`  
  Aangeroepen in `slide7.svelte` in `loadHiddenGems()`.

**Backend → externe API’s**

In `/api/hiddenGems/+server.js`:

- `getOwnedGames(fetch, steamid, { includeAppInfo: true })`  
- Filter op games met `0 < playtime_forever < 180` minuten (max 3 uur).
- Voor elke kandidaat-game:

  ```txt
  GET https://store.steampowered.com/appreviews/{appid}
      ?json=1
      &language=all
      &purchase_type=all
  ```

  via `getReviewSummary(fetch, appid)`.

### 2. Ruwe data (voorbeeld response van `/api/hiddenGems`)

```json
{
  "steamid": "76561198413110180",
  "gems": [
    {
      "appid": 123456,
      "name": "Indie Racer",
      "hours": 1.5,
      "steamRating": {
        "reviewScore": 9,
        "reviewScoreDesc": "Overwhelmingly Positive",
        "totalReviews": 3245,
        "positiveRatio": 96
      },
      "gemScore": 92
    },
    {
      "appid": 654321,
      "name": "Obscure Simulator",
      "hours": 0.8,
      "steamRating": {
        "reviewScore": 8,
        "reviewScoreDesc": "Very Positive",
        "totalReviews": 820,
        "positiveRatio": 93
      },
      "gemScore": 87
    }
  ]
}
```

De backend kan ook een lege lijst en een `message` teruggeven als er onvoldoende data is.

### 3. Bewerking van de data (frontend)

In `slide7.svelte`:

```js
const json = await res.json();

if (!res.ok || json.error) {
  error = json.error || 'Kon hidden gems niet laden.';
} else {
  gems = json.gems || [];
  if (!gems.length && json.message) {
    error = json.message;
  }
}
```

Geen extra transformaties; `gems` wordt 1-op-1 doorgegeven aan `<HiddenGemsList data={gems} />`.

### 4. Eindresultaat (zoals de slide het gebruikt)

```json
{
  "gems": [
    {
      "appid": 123456,
      "name": "Indie Racer",
      "hours": 1.5,
      "steamRating": {
        "reviewScore": 9,
        "reviewScoreDesc": "Overwhelmingly Positive",
        "totalReviews": 3245,
        "positiveRatio": 96
      },
      "gemScore": 92
    }
  ]
}
```

De lijstcomponent toont naam, uren, rating en een visuele representatie van `gemScore`.

---

## Slide 8 – Waardeverdeling van je library

### 1. API route(s)

**Frontend → backend**

- `GET /api/libraryValue?steamid={steamId}`  
  Aangeroepen in `slide8.svelte` in `loadLibraryValue()`.

**Backend → externe API’s**

In `/api/libraryValue/+server.js`:

- `getOwnedGames(fetch, steamid, { includeAppInfo: true, includePlayedFreeGames: false })`
- Voor elke game:

  ```txt
  GET https://store.steampowered.com/api/appdetails
      ?appids={appid}
      &cc=nl
      &filters=price_overview,genres
  ```

  via `getStoreDetails(fetch, appid, { includePrice: true, includeGenres: true })`.

### 2. Ruwe data (voorbeeld response van `/api/libraryValue`)

```json
{
  "steamid": "76561198413110180",
  "currency": "EUR",
  "totalValue": 523.47,
  "gamesPricedCount": 75,
  "totalOwnedCount": 140,
  "genres": [
    {
      "genre": "Racing",
      "value": 210.99,
      "count": 20,
      "percentage": 40.3
    },
    {
      "genre": "Simulation",
      "value": 160.50,
      "count": 15,
      "percentage": 30.7
    },
    {
      "genre": "Action",
      "value": 151.98,
      "count": 40,
      "percentage": 28.9
    }
  ],
  "mostExpensive": [
    {
      "appid": 284160,
      "name": "BeamNG.drive",
      "price": 24.99,
      "hours": 137.2
    },
    {
      "appid": 3058630,
      "name": "Assetto Corsa EVO",
      "price": 39.99,
      "hours": 5.0
    }
  ]
}
```

### 3. Bewerking van de data (frontend)

In `slide8.svelte`:

- Laden en opslaan:

  ```js
  const json = await res.json();

  if (!res.ok || json.error) {
    error = json.error || 'Kon library waarde niet laden.';
  } else {
    if (json.message && (!json.genres || !json.genres.length)) {
      error = json.message;
    }
    totalValue = json.totalValue || 0;
    currency = json.currency || 'EUR';
    gamesPricedCount = json.gamesPricedCount || 0;
    totalOwnedCount = json.totalOwnedCount || 0;
    genres = json.genres || [];
    mostExpensive = json.mostExpensive || [];
  }
  ```

- `genres` wordt doorgegeven aan `<LibraryValueChart data={genres} {currency} />`.
- `mostExpensive` wordt gebruikt in de tekstuele lijst onder de grafiek.

### 4. Eindresultaat (zoals de slide het gebruikt)

```json
{
  "summary": {
    "totalValue": 523.47,
    "currency": "EUR",
    "gamesPricedCount": 75,
    "totalOwnedCount": 140
  },
  "genreValue": [
    { "genre": "Racing", "value": 210.99, "percentage": 40.3 },
    { "genre": "Simulation", "value": 160.50, "percentage": 30.7 }
  ],
  "mostExpensive": [
    { "appid": 284160, "name": "BeamNG.drive", "price": 24.99, "hours": 137.2 }
  ]
}
```

---

## Slide 9 – Jouw Steam speeluniversum (Bubble Galaxy)

### 1. API route(s)

**Frontend → backend**

- `GET /api/ownedGamesSimple?steamid={steamId}`  
  Aangeroepen in `slide9.svelte` in `loadGames()`.

**Backend → externe API’s**

In `/api/ownedGamesSimple/+server.js`:

- `getOwnedGames(fetch, steamid, { includeAppInfo: true })`  
  → Steam Web API `GetOwnedGames`.

### 2. Ruwe data (voorbeeld response van `/api/ownedGamesSimple`)

De backend maakt een eenvoudige lijst van games met meer dan 10 uur speeltijd:

```json
{
  "steamid": "76561198413110180",
  "totalGames": 140,
  "withPlaytime": 25,
  "games": [
    {
      "appid": 284160,
      "name": "BeamNG.drive",
      "hours": 137.2
    },
    {
      "appid": 244210,
      "name": "Assetto Corsa",
      "hours": 56.7
    },
    {
      "appid": 500,
      "name": "Left 4 Dead",
      "hours": 19.0
    }
  ]
}
```

### 3. Bewerking van de data (frontend)

In `slide9.svelte`:

```js
const json = await res.json();

if (!res.ok || json.error) {
  error = json.error || 'Kon games niet laden.';
} else {
  games = json.games || [];
}
```

Daarna wordt `games` direct doorgegeven aan:

```svelte
<SteamBubbleGalaxy data={games} width={700} height={450} />
```

De D3-component bepaalt de bubbelgrootte op basis van `hours`.

### 4. Eindresultaat (zoals de slide het gebruikt)

```json
{
  "games": [
    {
      "appid": 284160,
      "name": "BeamNG.drive",
      "hours": 137.2
    },
    {
      "appid": 244210,
      "name": "Assetto Corsa",
      "hours": 56.7
    },
    {
      "appid": 500,
      "name": "Left 4 Dead",
      "hours": 19.0
    }
  ]
}
```

De bubble-galaxy visualiseert dit als een soort sterrenstelsel waar speeltijd de bubbelgrootte bepaalt.

---
