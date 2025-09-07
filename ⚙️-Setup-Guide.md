This page explains how to set up and run the Pokémon Catch Minigame on your Twitch stream.

# Requirements
- Node.js (v18 or higher recommended)
- A Twitch account for your bot (you can use your own)
- OBS, Streamlabs, or another streaming software

## 1. Download the game files from GitHub:
👉 [Pokemon-catch-minigame](https://github.com/rosesplace/Pokemon-catch-minigame)

## 2. Edit config.json:
- botUsername → Your bot’s Twitch username
- oauthToken → Your Twitch OAuth token
- channel → Your Twitch channel name

## 3. Get your OAuth token:
- Go to [Twitch Token Generator](https://twitchtokengenerator.com/)
- Select Custom Scope Token
- Scopes required: "chat:read" & "chat:edit"
- Copy the avvess token into "config.json" (replace the X's only: oauth:xxxxxxxxxxxx)

## 4. Run the bot:
- Use the provided "start.exe"

## 5. Adding the Overlay to OBS
- In OBS/Streamlabs, add a new Browser Source.
- Set the URL to your local file: (file:///C:/path-to-your-folder/overlay.html)
- Check "control audio with obs"
- Adjust the size and position as needed.
- Pokémon will now appear in your stream when spawned!