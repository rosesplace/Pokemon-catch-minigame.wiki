# 🎮 Pokémon Catch Minigame – Setup Guide

This page explains how to set up and run the **Pokémon Catch Minigame** on your Twitch stream.

---

## 🖥 Requirements
- **Node.js** (v18 or higher recommended)  
- **OBS, Streamlabs, or other streaming software**  

---

## 📥 1. Download the game files
👉 [Pokemon-catch-minigame](https://github.com/rosesplace/Pokemon-catch-minigame)

---

## ⚙️ 2. Configure `config.json5`

Open `config.json5` in a text editor and adjust to your needs.  
(JSON5 allows comments and trailing commas for easier editing.)

### Basic settings
- `channel` → your Twitch channel name (lowercase)  
- `prefix` → bot command prefix (default: `!`)  

### Timers (all configurable)
- `spawnIntervalMin` / `spawnIntervalMax` → how often Pokémon appear (seconds)  
- `fleeTimeMin` / `fleeTimeMax` → how long before they flee (seconds)  
- `eggHatchMinutes` → egg hatch time (minutes)  
- `eggCooldownHours` → cooldown before claiming a new egg (hours)  
- `giveawayDuration` → how long giveaways stay open (seconds)  

### Extra features
- `enableGiveaways` → toggle giveaway system (`true` or `false`)  
- `specialEvent` → seasonal spawns (e.g. `"halloween"`, `"winter"`, `"valentine"`, `"summer"`, etc.)  
- `difficulty` → catch rate difficulty (`easy`, `normal`, `hard`)  

### AI_Licia integration (optional)
Add these if you use AI_Licia as a Twitch AI co-host:  
```json5
"enableAILiciaIntegration": true,
"aiLiciaApiKey": "YOUR_API_KEY",
"aiLiciaImmediate": false, // true = Alicia reacts instantly
"aiLiciaEvents": {
  "spawn": true,
  "catch": true,
  "hatch": true,
  "giveaway": true,
  "seasonal": true
}
```

---

## ▶️ 3. Run the bot
- Launch the bot with **`pokecharmbot.exe`**  
- Give "pokecharm" moderator or VIP in your Twitch chat.  
- If successful, you’ll see logs confirming connection:  

```
✅ Bot connected, starting auto spawns...
✅ WebSocket overlay server running on ws://localhost:8080
```

---

## 🎨 4. Add Overlay to OBS
1. In OBS/Streamlabs, add a new **Browser Source**  
2. Set the URL to your local file, e.g.:  

```
file:///C:/path-to-your-folder/overlay.html
```

3. Check **"Control audio via OBS"**  
4. Set resolution: **1080 x 720**  
5. Resize/reposition as needed  

Pokémon, Eggs, Evolutions, Seasonal Events, Giveaways, and AI_Licia reactions (if enabled) will now appear directly in your stream overlay!  

---
