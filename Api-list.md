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

