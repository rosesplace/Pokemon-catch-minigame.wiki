This page explains how to set up and run the Pokémon Catch Minigame on your Twitch stream.

# Requirements
- Node.js (v18 or higher recommended)
- A Twitch account for your bot (you can use your own)
- OBS, Streamlabs, or another streaming software

## 1. Download the game files from GitHub:
👉 [Pokemon-catch-minigame](https://github.com/rosesplace/Pokemon-catch-minigame)

## 2. Edit config.json:
- channel → Your Twitch channel name
The bot always runs as pokecharm, you do not need your own OAuth key.

## 3. Run the bot:
- Use the provided "pokecharmbot.exe"

## 4. Adding the Overlay to OBS
- In OBS/Streamlabs, add a new Browser Source.
- Set the URL to your local file: (file:///C:/path-to-your-folder/overlay.html)
- Check "control audio with obs"
- Make sure it is 1080x720
- Adjust the size and position as needed.
- Pokémon will now appear in your stream when spawned!