# 1. Download the game files from GitHub:
👉 [Pokemon-catch-minigame](https://github.com/rosesplace/Pokemon-catch-minigame)

# 2. Edit config.json:
- botUsername → Your bot’s Twitch username
- oauthToken → Your Twitch OAuth token
- channel → Your Twitch channel name

# 3. Get your OAuth token:
- Go to [Twitch Token Generator](https://twitchtokengenerator.com/)
- Select Custom Scope Token
- Scopes required: "chat:read" & "chat:edit"
- Copy the token into "config.json"

# 4. Run the bot:
- Use the provided "start.exe"

# 5. Add the overlay to OBS/Streamlabs:
- Add a Browser Source
- Point it to your local overlay.html file
- Check "control audio with obs"