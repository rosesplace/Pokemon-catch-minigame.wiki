# 🎮 Commands Overview

## 🕹 Catching
- **!catch → Try to catch with a Poké Ball**  
- **!catch greatball → Use a Great Ball (higher chance)**  
- **!catch ultraball → Use an Ultra Ball (even higher chance)**  
- **!catch masterball → Use a Master Ball (guaranteed)**  

*(Catch success depends on difficulty set in `config.json5`: `easy`, `normal`, or `hard`)*

---

## 📖 Pokédex
- **!pokedex → Shows the Pokémon you’ve caught**  

---

## 🥚 Eggs
- **!egg → Claim your daily Mystery Egg**  
- **!hatch → Check your egg timer / hatch when ready**  

---

## 🗒 Quests
- **!quest → View your daily quest**  
- **!quests → Alias for !quest**  

---

## 🎉 Giveaways *(if enabled in config.json5)*
- **!giveaway [name/id] → Start a giveaway (mods only)**  
- **!join → Enter the active giveaway**  

Giveaway ends after the configured `giveawayDuration`.  
Winner is chosen randomly (auto-reroll if they already own the Pokémon).  

---

## 🎃 Seasonal Events
- **!pokeevent → Show which special seasonal event is active**  
Supported event values:  
- `"halloween"` → Ghost-types  
- `"winter"` → Ice-types  
- `"valentine"` → Fairy-types  
- `"summer"` → Water-types  
- `"spring"` → Grass & Bug-types  
- `"desert"` → Ground & Rock-types  
- `"storm"` → Electric-types  
- `"dragonfest"` → Dragon-types  

---

## 🛠 Moderator Only
- **!pokemon → Spawn a random Pokémon**  
- **!pokemon <id> → Spawn by Pokémon ID**  
- **!pokemon <name> → Spawn by Pokémon name**  
- **!giveaway [name/id] → Start a giveaway**  
- **!pokestop → Force the current Pokémon to flee**  

---
