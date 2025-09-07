# 🎮 Pokémon Catch Minigame – Setup Guide

This page explains how to set up and run the **Pokémon Catch Minigame** on your Twitch stream.

---

## 🖥 Requirements
- **Node.js** (v18 or higher recommended)  
- **A Twitch account** for your bot (default is `pokecharm`)  
- **OBS, Streamlabs, or other streaming software**  

---

## 📥 1. Download the game files
👉 [Pokemon-catch-minigame](https://github.com/rosesplace/Pokemon-catch-minigame)

---

## ⚙️ 2. Configure `config.json`

Open `config.json` in a text editor and adjust to your needs.  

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
- `giveawaysEnabled` → toggle giveaway system (`true` or `false`)  
- `specialEvent` → seasonal spawns (e.g. `"halloween"`, `"winter"`, `"valentine"`, `"summer"`, etc.)  

---

## ▶️ 3. Run the bot
- Launch the bot with **`pokecharmbot.exe`**  
- If successful, you’ll see logs confirming connection:  

---

✅ Bot connected, starting auto spawns...
✅ WebSocket overlay server running on ws://localhost:8080

---

## 🎨 4. Add Overlay to OBS
1. In OBS/Streamlabs, add a new **Browser Source**  
2. Set the URL to your local file, e.g.:  file:///C:/path-to-your-folder/overlay.html

---

3. Check **"Control audio via OBS"**  
4. Set resolution: **1080 x 720**  
5. Resize/reposition as needed  

Pokémon, Eggs, Evolutions, Seasonal Events, and Giveaways will now appear directly in your stream overlay!  

---



