# JohnBoard

A shared Discord soundboard for Windows 10 and 11 (x64). Each Discord server gets up to 1,000 sounds, searchable by name and tags.

**[Download JohnBoard for Windows](https://github.com/Kesslur/JohnBoard-Desktop/releases/latest/download/JohnBoard-Windows.zip)**

1. Extract the whole ZIP and run **JohnBoard.exe**. Keep the other files alongside it. Microsoft Edge WebView2 is required.
2. Choose **Link Discord** and approve the sign-in. If the bot is already in your server, skip the invite. Otherwise a server manager can [invite JohnBoard](https://discord.com/oauth2/authorize?client_id=1584252580127711346&scope=bot&permissions=3146752) once.
3. Join a regular voice channel in Discord. Your microphone can stay muted. Select that channel in JohnBoard. The bot joins deafened on first play.
4. Upload a short sound (up to 30 seconds and 15 MB). Use the headphones for a private preview or Play for everyone in the call. Listeners only need Discord.

## Before testing

Server uploads are stored on the operator's host and shared across that server's voice channels. Only upload files you have permission to share. You can edit or delete your own clips. Favorites and recent plays stay local.

The desktop app sends a signed Discord identity proof to the operator's host over an encrypted connection. The host can see your IP address and Discord ID. Discord API access and refresh tokens stay on your PC. Private peer boards use direct connections that may reveal your IP address to peers.

JohnBoard runs in the tray and starts with Windows by default. The tray menu lets you change startup, quit or check for signed updates. The app checks this repository automatically. The ZIP contains the desktop app only.

This is a test build. Report problems without posting credentials, callback URLs, private board codes or database files.
