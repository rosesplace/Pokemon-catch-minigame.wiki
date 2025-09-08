# ✨ PokéCharm Bot Features

Welcome to **PokéCharm** — the Twitch Pokémon Catching Minigame bot!  
This document lists all currently supported features.

---

### 🧪 Beta Testers
- [Rosesplace](https://www.twitch.tv/rosesplace) (Creator)  
- [FUNFamilyGaming](https://www.twitch.tv/funfamilygaming)  
- [Savallusion](https://www.twitch.tv/savallusion)  
- [VtoonNyx](https://www.twitch.tv/vtoonnyx)  
- [Gwinthor](https://www.twitch.tv/gwinthor)  

---

## 🎮 Core
- Twitch chat integration with **tmi.js**.  
- Overlay via **WebSocket server** (`ws://localhost:8080`) for OBS/Streamlabs.  
- **Crash logger** → errors written to `logs/crash.log`.  
- Configurable via **`config.json5`** (supports comments + trailing commas):  
  - Timers (spawn, flee, egg hatch, egg cooldown, giveaway).  
  - Toggles (giveaways, seasonal events, AI_Licia integration).  
  - Channel, prefix, and quest templates.  
  - **Difficulty settings** (`easy`, `normal`, `hard`) → changes catch rates.  
- Automatic random spawn loop.  

---

## 🐾 Pokémon Spawning & Catching
- Wild Pokémon spawn automatically on a timer, or manually with `!pokemon`.  
- Despawn after a configurable random time (`fleeTimeMin`–`fleeTimeMax`).  
- Catch mechanics:
  - **Difficulty-based success rates:**  
    - Easy → higher catch rates  
    - Normal → balanced (default)  
    - Hard → lower catch rates  
  - Catch lock → prevents multiple users catching the same Pokémon simultaneously.  
  - Flee timer **pauses during a catch attempt** and resumes on failure.  
  - Successful catches go to user’s Pokédex.  
- Shiny Pokémon included (rare chance ✨).  
- Prevents duplicate catches (you can’t catch the same species twice).  

---

## 📖 Pokédex
- Each user has a personal Pokédex stored in `pokedex.json`.  
- View with `!pokedex`.  
- Saved Pokémon include:
  - ID, name, sprite, shiny status, and timestamp.  

---

## 🥚 Mystery Eggs
- Claim with `!egg` (once every `eggCooldownHours`).  
- Hatch after `eggHatchMinutes` or check timer with `!hatch`.  
- Eggs hatch into random Pokémon (with shiny chance).  
- Stored in `eggs.json`.  

---

## 🌱 Evolution System
- `!evolve <Pokémon>` → evolve a Pokémon after owning it for **3+ days**.  
- Uses `evolvesTo` data from `pokemon.json`.  
- Multi-path evolutions supported (user chooses with `!evolve <name>`).  
- Evolution animations broadcast to overlay.  

---

## 📜 Daily Quests
- Each user gets **1 daily quest**, stored in `quests.json`.  
- Assigned randomly from the pool in `config.json5`.  
- Progress auto-tracks on catches, hatches, and evolutions.  
- Quests include:
  - Catch count, streaks, type-specific, variety.  
  - Pokéball-only catches.  
  - Time-of-day catches.  
  - Hatch or evolve Pokémon.  
  - Check egg or Pokédex.  
- **Rewards:** Completing a quest grants a guaranteed catch on the next attempt.  
- Quests reset at midnight automatically.  

---

## 🎁 Giveaways
- Controlled by `enableGiveaways` in `config.json5`.  
- Mods start giveaways with `!giveaway [name/id]`.  
  - Leave blank for a random rare (✨ shiny).  
- Chatters join with `!join`.  
- At the end of the timer (`giveawayDuration` in config), the bot picks a random winner.  
- Auto-reroll if winner already owns the Pokémon.  
- Winner’s prize is added directly to their Pokédex.  
- Giveaway winner announced in chat and overlay.  

---

## 🎃 Seasonal Events
- Controlled by `"specialEvent"` in `config.json5`.  
- Alters spawn pool during special events.  
- Supported values:
  - `halloween` → Ghost-types  
  - `winter` → Ice-types  
  - `valentine` → Fairy-types  
  - `summer` → Water-types  
  - `spring` → Grass & Bug-types  
  - `desert` → Ground & Rock-types  
  - `storm` → Electric-types  
  - `dragonfest` → Dragon-types  
- `!pokeevent` → shows current active event in chat.  

---

## 🤖 AI_Licia Integration
- Optional integration via `aiLiciaApiKey` in `config.json5`.  
- Events can be individually toggled in `aiLiciaEvents`:  
  - `spawn`, `catch`, `hatch`, `giveaway`, `seasonal`.  
- Two modes:  
  - **Immediate (`/generations`)** → Alicia reacts instantly in stream.  
  - **Context (`/events`)** → Adds info to her memory for later use.  
- Confirmation logs in console for each event sent.  

---

## 💬 Chat Commands

### Viewer Commands
```
!catch [pokeball|greatball|ultraball|masterball]  → Attempt a catch (success depends on difficulty)
!pokedex                                          → Show your Pokédex
!quest / !quests                                  → Show your current quest
!egg                                              → Claim daily Mystery Egg
!hatch                                            → Check egg or hatch it
!join                                             → Enter an active giveaway
!pokeevent                                        → Show the current seasonal event
```

### Moderator Commands
```
!pokemon                                          → Spawn random Pokémon
!pokemon <id>                                     → Spawn by ID
!pokemon <name>                                   → Spawn by name
!giveaway [name/id]                               → Start a giveaway
!pokestop                                         → Force current Pokémon to flee
```
