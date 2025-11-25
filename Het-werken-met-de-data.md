# De data per slide — Volledig Overzicht

In dit document staat per slide exact:

- hoe de data binnenkomt (Steam API, SvelteKit route),
- hoe de data wordt verwerkt (`+server.js`),
- hoe de output eruitziet (JSON-format),
- hoe de slide component het gebruikt.

---

# Slide 1 — Start / Profiel & SteamID

## Input

**Bronnen:**
- Steam login: `src/routes/auth/steam/+server.js`
- Preset IDs: `src/lib/presetSteamIds.js`
- Steam Web API: `ISteamUser/GetPlayerSummaries`
- Route: `src/routes/api/profile/+server.js`

### Preset Steam-IDs
```js
export const presetSteamIds = [
  { label: 'JamieB2005', id: '76561198413110180' },
  { label: 'Than',        id: '76561198099044122' },
  { label: 'Rival',       id: '76561199109604459' },
  { label: 'Daveyb2005',  id: '76561198302269740' }
];
```

### Ruwe Steam API data
```json
{
  "response": {
    "players": [
      {
        "steamid": "76561198413110180",
        "personaname": "Jamie",
        "avatarfull": "https://.../avatar.jpg",
        "communityvisibilitystate": 3
      }
    ]
  }
}
```

## Verwerking in `/api/profile/+server.js`

1. Haalt steamid op  
2. Roept `getPlayerSummaries` aan  
3. Stuurt `{ steamid, player }` terug

### Output
```json
{
  "steamid": "76561198413110180",
  "player": {
    "steamid": "76561198413110180",
    "personaname": "Jamie",
    "avatarfull": "https://.../avatar.jpg",
    "communityvisibilitystate": 3
  }
}
```

## Gebruik in slide
`src/lib/slides/slide1.svelte`

---

# Slide 2 — Top Games

## Input
Steam API: `IPlayerService/GetOwnedGames`  
Route: `src/routes/api/top-games/+server.js`

### Ruwe data
```json
{
  "appid": 570,
  "name": "Dota 2",
  "playtime_forever": 12345
}
```

## Verwerking

- sorteert op speeltijd  
- neemt top 5  
- zet minuten → uren  
- maakt eenvoudig object per game  

### Output
```json
{
  "steamid": "76561198413110180",
  "topGames": [
    {
      "appid": 570,
      "name": "Dota 2",
      "minutes": 12345,
      "hours": 205.8,
      "value": 205.8
    }
  ]
}
```

## Gebruik
Slides:  
`slide2.svelte` → donut + bar chart

---

# Slide 3 — Genres

## Input
- Owned games  
- Store API genres via `getStoreDetails`  
- Route: `src/routes/api/genres/+server.js`

### Store-genre
```json
{
  "steam_appid": 570,
  "genres": [{ "id": "1", "description": "Action"}]
}
```

## Verwerking

- haalt store-genre per game  
- optelt uren per genre  
- berekent percentage  
- sorteert top 12  

### Output
```json
{
  "genre": "Action",
  "hours": 210.4,
  "percentage": 48.7,
  "games": [
    { "name": "Dota 2", "hours": 205.8 },
    { "name": "CS2", "hours": 4.6 }
  ]
}
```

## Gebruik
`slide3.svelte` + `slide3.1.svelte`

---

# Slide 4 — Achievements Percentage

## Input
- `GetSchemaForGame`
- `GetPlayerAchievements`
- Route: `src/routes/api/achievements/+server.js`

### Achievement entry
```json
{
  "apiName": "WIN_100_GAMES",
  "displayName": "Veteran",
  "description": "Win 100 matches.",
  "achieved": true,
  "icon": "https://.../icon.jpg",
  "unlocktime": 1700000000
}
```

## Verwerking
Matcht schema + player data → berekent percentage

### Output
```json
{
  "steamid": "76561198413110180",
  "appid": "570",
  "total": 150,
  "unlocked": 40,
  "percentage": 26.7,
  "achievements": [ ... ]
}
```

## Gebruik
`slide4.svelte` + `slide4.1.svelte` (RadialProgress)

---

# Slide 5 — Vrienden Vergelijking

## Input
- `GetFriendList`
- `GetOwnedGames`
- `GetPlayerSummaries`
- Route: `src/routes/api/friends-stats/+server.js`

## Verwerking

Per vriend:
```json
{
  "steamid": "7656...",
  "personaname": "FriendOne",
  "avatar": "https://.../avatar.jpg",
  "totalGames": 200,
  "totalHours": 600.5,
  "recentHours": 8.0,
  "isSelf": false
}
```

### Output
```json
{
  "steamid": "76561198413110180",
  "friendsCount": 12,
  "players": [ ... ]
}
```

## Gebruik
`slide5.svelte` + `slide5.1.svelte` (D3 scatterplot)

---

# Slide 6 — Achievement Tijdlijn

## Input
Zelfde API data als Slide 4.

## Verwerking (in component)
`slide6.1.svelte`:

- filtert achievements met `achieved === true`
- zet `unlocktime` om naar Date  
- sorteert op datum  
- maakt D3 tijdlijn  

## Gebruik
`src/lib/slides/slide6.svelte`

---

# Slide 7 — Hidden Gems

## Input
- Owned games  
- Review summary via `getReviewSummary`  
- Route: `src/routes/api/hidden-gems/+server.js`

### Review summary
```json
{
  "reviewScore": 9,
  "reviewScoreDesc": "Overweldigend positief",
  "totalReviews": 15000,
  "positiveRatio": 96
}
```

## Verwerking
Berekent `gemScore` op basis van:

- jouw uren  
- review score  
- aantal reviews  
- positive ratio  

### Output
```json
{
  "steamid": "76561198413110180",
  "gems": [
    {
      "appid": 12345,
      "name": "Indie Gem",
      "hours": 2.5,
      "steamRating": {
        "reviewScore": 9,
        "reviewScoreDesc": "Overweldigend positief",
        "totalReviews": 15000,
        "positiveRatio": 96
      },
      "gemScore": 87
    }
  ]
}
```

## Gebruik
`slide7.svelte` + `slide7.1.svelte`

---

# Slide 8 — Library Waarde

## Input
- Owned games  
- Store API price info  
- Route: `src/routes/api/library-value/+server.js`

### Per game
```json
{
  "appid": 570,
  "name": "Dota 2",
  "price": 19.99,
  "currency": "EUR",
  "genre": "Action",
  "hours": 205.8
}
```

## Verwerking

- totale waarde  
- genre waarde  
- duurste games  

### Output
```json
{
  "steamid": "76561198413110180",
  "currency": "EUR",
  "totalValue": 1234.56,
  "gamesPricedCount": 80,
  "totalOwnedCount": 156,
  "genres": [
    { "genre": "Action", "value": 400.0, "count": 25, "percentage": 32.4 }
  ],
  "mostExpensive": [
    { "appid": 11111, "name": "AAA Game", "price": 69.99, "hours": 10.0 }
  ]
}
```

## Gebruik
`slide8.svelte` + `slide8.1.svelte`

---

# Slide 9 — Speeluniversum (Bubblediagram)

## Input
Route: `src/routes/api/owned-games-simple/+server.js`

### Per game
```json
{
  "appid": 570,
  "name": "Dota 2",
  "hours": 205.8
}
```

## Verwerking

- alleen games > 10 uur  
- sorteert op uren  

### Output
```json
{
  "steamid": "76561198413110180",
  "totalGames": 156,
  "withPlaytime": 80,
  "games": [
    { "appid": 570, "name": "Dota 2", "hours": 205.8 }
  ]
}
```

## Gebruik
`slide9.svelte` + `slide9.1.svelte` (D3 force simulation)

---

# Samenvatting

```
Steam API
→ SvelteKit API routes
→ JSON output
→ Slide componenten
→ Visualisaties
```

Dit bestand beschrijft de volledige datastroom van al je 9 slides, gebaseerd op de echte code in je repo.
