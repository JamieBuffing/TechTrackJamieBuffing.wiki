
# Het werken met de data — per slide

Op deze pagina laat ik per slide zien hoe de data door mijn applicatie gaat:

1. Hoe de data ruw binnenkomt  
2. Wat er met de data gebeurt (in woorden)  
3. Hoe de data er uiteindelijk uitziet als de slide ermee werkt  

---

## Slide 1 – Profiel

### 1. Ruwe data (voorbeeld)

```json
{
  "steamId": "76561198413110180",
  "personaname": "Jamie",
  "avatarfull": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/avatars/...",
  "profileurl": "https://steamcommunity.com/profiles/76561198413110180",
  "loccountrycode": "NL",
  "timecreated": 1504212345
}
```

### 2. Wat er met de data gebeurt

- Ruwe profieldata wordt vertaald naar UI-informatie.  
- Alleen relevante velden worden behouden.  
- Tijdstempels worden leesbaar gemaakt.

### 3. Uiteindelijke data voor de slide

```json
{
  "steamId": "76561198413110180",
  "name": "Jamie",
  "avatar": "https://steamcdn-a.akamaihd.net/steamcommunity/public/images/avatars/...",
  "profileUrl": "https://steamcommunity.com/profiles/76561198413110180",
  "country": "NL",
  "memberSinceYear": 2017
}
```

---

## Slide 2 – Top 5 meest gespeelde games

### 1. Ruwe data (voorbeeld)

```json
{
  "response": {
    "game_count": 42,
    "games": [
      { "appid": 250820, "name": "SteamVR", "playtime_forever": 59790 },
      { "appid": 244210, "name": "Assetto Corsa", "playtime_forever": 12345 }
    ]
  }
}
```

### 2. Wat er met de data gebeurt

- Speeltijd wordt omgerekend naar uren.  
- Games worden gesorteerd op speeltijd.  
- Alleen de top 5 blijft over.

### 3. Uiteindelijke data voor de slide

```json
[
  { "appid": 250820, "name": "SteamVR", "hours": 998 },
  { "appid": 244210, "name": "Assetto Corsa", "hours": 206 }
]
```

---

## Slide 3 – Genres & speelverdeling

### 1. Ruwe data (voorbeeld)

```json
[
  { "appid": 244210, "name": "Assetto Corsa", "genres": ["Racing", "Simulation"], "playtime_forever": 12345 },
  { "appid": 250820, "name": "SteamVR", "genres": ["Utilities"], "playtime_forever": 59790 }
]
```

### 2. Wat er met de data gebeurt

- Speeltijd per genre wordt berekend.  
- Percentages worden bepaald.  
- Alle genres worden samengevoegd in één lijst.

### 3. Uiteindelijke data voor de slide

```json
[
  { "genre": "Racing", "totalHours": 206, "percentage": 15 },
  { "genre": "Simulation", "totalHours": 206, "percentage": 15 },
  { "genre": "Utilities", "totalHours": 998, "percentage": 70 }
]
```

---

## Slide 4 – Achievement progress per game

### 1. Ruwe data (voorbeeld)

**Games om te kiezen**

```json
[
  { "appid": 244210, "name": "Assetto Corsa" },
  { "appid": 570, "name": "Dota 2" }
]
```

**Achievements van speler**

```json
[
  { "apiname": "AC_ONEHUNDRED", "achieved": 1, "unlocktime": 1509179378 },
  { "apiname": "AC_TIMEATTACK_10", "achieved": 0, "unlocktime": 0 }
]
```

**Achievement meta-data**

```json
[
  { "name": "AC_ONEHUNDRED", "displayName": "Drive 100 km", "description": "Complete 100 km", "icon": "https://...", "icongray": "https://..." }
]
```

### 2. Wat er met de data gebeurt

- Achievements worden gekoppeld aan meta-data.  
- Percentage behaald wordt berekend.  
- Data wordt gesplitst in unlocked en locked.

### 3. Uiteindelijke data voor de slide

```json
{
  "selectedGame": { "appid": 244210, "name": "Assetto Corsa" },
  "total": 200,
  "unlockedCount": 12,
  "percentage": 6,
  "unlocked": [
    {
      "name": "AC_ONEHUNDRED",
      "title": "Drive 100 km",
      "description": "Complete 100 km",
      "icon": "https://...",
      "unlockedAt": "2017-10-28T12:29:38Z"
    }
  ],
  "locked": [
    { "name": "AC_TIMEATTACK_10", "title": "Time Attack Master", "description": "Complete 10 events", "icongray": "https://..." }
  ]
}
```

---

## Slide 5 – Friends stats

### 1. Ruwe data (voorbeeld)

```json
[
  { "steamId": "76561198000000001", "personaname": "Friend One", "commonGames": 12, "totalPlaytimeTogether": 3456 }
]
```

### 2. Wat er met de data gebeurt

- Gezamenlijke uren worden omgerekend.  
- Ranking wordt bepaald.  

### 3. Uiteindelijke data

```json
[
  { "name": "Friend One", "commonGames": 12, "hoursTogether": 58 }
]
```

---

## Slide 6 – Top games + achievement overview

### 1. Ruwe data (voorbeeld)

```json
[
  { "appid": 244210, "name": "Assetto Corsa", "playtime_forever": 12345 }
]
```

**Achievement-samenvatting**

```json
[
  { "appid": 244210, "total": 200, "unlocked": 12 }
]
```

### 2. Wat er met de data gebeurt

- Speeltijd omgerekend naar uren.  
- Achievements percentage berekend.  
- Koppelen per game.

### 3. Uiteindelijke data

```json
[
  { "appid": 244210, "name": "Assetto Corsa", "hours": 206, "achievementPercentage": 6 }
]
```

---

## Slide 7 – Hidden gems

### 1. Ruwe data (voorbeeld)

```json
[
  { "appid": 123, "name": "Indie Racer", "playtime_forever": 30, "globalPlaytimeAverage": 600, "metacriticScore": 88 }
]
```

### 2. Wat er met de data gebeurt

- Games met hoge wereldscore maar lage persoonlijke speeltijd worden gezocht.

### 3. Uiteindelijke data

```json
[
  { "appid": 123, "name": "Indie Racer", "hoursPlayed": 1, "reason": "Hoge wereldwijde waardering, weinig door jou gespeeld" }
]
```

---

## Slide 8 – Library value

### 1. Ruwe data (voorbeeld)

```json
[
  { "appid": 244210, "name": "Assetto Corsa", "priceFinal": 499, "currency": "EUR", "owned": true }
]
```

### 2. Wat er met de data gebeurt

- Prijs omgerekend naar euro's.  
- Totale bibliotheekwaarde berekend.

### 3. Uiteindelijke data

```json
{
  "totalGames": 42,
  "totalValue": 350.75,
  "games": [
    { "name": "Assetto Corsa", "price": 4.99, "hoursPlayed": 206 }
  ]
}
```

---

## Slide 9 – Simple owned games

### 1. Ruwe data (voorbeeld)

```json
{
  "response": {
    "games": [
      { "appid": 244210, "name": "Assetto Corsa", "playtime_forever": 12345 },
      { "appid": 250820, "name": "SteamVR", "playtime_forever": 59790 }
    ]
  }
}
```

### 2. Wat er met de data gebeurt

- Speeltijd wordt omgezet naar uren.  
- Lijst wordt versimpeld.

### 3. Uiteindelijke data

```json
[
  { "appid": 244210, "name": "Assetto Corsa", "hours": 206 },
  { "appid": 250820, "name": "SteamVR", "hours": 998 }
]
```

---
