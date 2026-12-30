# JohnBoard

A shared Discord soundboard for Windows 10 and 11 (x64). Each Discord server gets up to 1,000 sounds, searchable by name and tags.

**[Download JohnBoard for Windows](https://github.com/Kesslur/JohnBoard-Desktop/releases/latest/download/JohnBoard-Windows.zip)**

Read the [privacy policy](https://github.com/Kesslur/JohnBoard/blob/main/PRIVACY.md) here, in Settings or before linking Discord.

1. Extract the whole ZIP and run **JohnBoard.exe**. Keep the other files alongside it. Microsoft Edge WebView2 is required.
2. Choose **Link Discord** and approve the sign-in. In Discord, open your server and click a voice channel with a speaker icon. Use the same account you linked to JohnBoard.
3. Your channel appears automatically in JohnBoard. Select **Open** to see the shared sounds. Your mic can stay muted. Undeafen to play. The bot joins deafened on first play.
4. Upload a short sound (up to 30 seconds and 15 MB). Use the headphones for a private preview or Play for everyone in the call. Listeners only need Discord.

Already have JohnBoard on your server? Just join voice. If the server needs the bot, a server manager can expand **Is JohnBoard missing from your server?** and choose **Invite JohnBoard** once.

## Privacy controls

Expired logins are cleaned up automatically. Signing out keeps your library. To erase your data, open **Settings → Delete my data** and check the account before confirming.

* **This PC and all servers** permanently removes your uploads on every server on the host, revokes your host logins and clears this account on this PC. Both apps need v1.9.0 or later. No voice connection is required.
* **This PC only** works offline and leaves your server uploads in place. Guests can clear their local guest profile.

Original files and copies on other devices remain. Remove sounds from private shared boards before deleting your board keys if you want the deletion to sync to other members.

## Playback and voice

Use **Pause** at the top right of the player, then **Resume** to continue from the same spot. This works for private previews and for sounds you play in Discord. Discord playback needs both the desktop and host on v1.7.0 or later. If someone plays a new sound, it replaces the paused one.

Press **Esc** or click the square on the active sound to stop it. The bot stays connected.

With both apps on v1.6.0 or later, **In voice** means the bot is connected. There is no idle timeout. If you brought the bot in by playing the first clip, **Leave** appears beside the channel picker. Click it to disconnect JohnBoard while you stay in Discord. Your library and search stay open. Playing another sound brings the bot back.

Friends can play sounds without taking over your Leave button. The bot leaves automatically when the person who brought it in disconnects from voice or moves to another channel. Closing or minimizing JohnBoard leaves the bot connected.

## Library controls

The top card shows your server or personal library. Pause, Mute, Volume and the channel picker stay within reach while you scroll. JohnBoard remembers your window size and Discord volume on this PC. The gear opens Settings, where you can switch Discord accounts and check for updates.

Use the middle panel for favorites, recently played sounds, search, tags and sorting. Press **/** to search. Select **Tags** to see all tags or click a tag to toggle it. **All sounds** resets your filters. Each row has Play, private preview, Favorite and Edit controls. Only the uploader can edit a sound.

Select **Untagged** beside **Tags** to see only sounds without tags. The count reflects your current view and search. This clears any selected tags. Click **Untagged** again to turn it off. You can also find this filter in **Tags → Untagged → Apply**.

JohnBoard loads the server icon and banner from Discord’s CDN. With both apps on v1.5.0 or later, changes appear while the library is open. If you see initials or a waveform, check **Settings → Server artwork**. You can refresh the images there. If the host reports no artwork or version, ask the operator to use **Check for updates** on the bot PC. This does not require another Discord invite.

If the host restarts, JohnBoard shows **Reconnecting…** and keeps your open library and filters for about a minute. Playback and uploads pause until the connection returns. Click Play again when ready. JohnBoard never queues a missed click for later playback.

## Add sounds

Drop one or more audio files onto **Drop sounds here** for an immediate import. The highlighted area shows which library will receive them. Each sound uses its filename without the extension and starts with no tags, even when you have a tag filter selected.

Click anywhere in the same area to open the file picker. Choose one or more tags to apply to every file in the batch, then select **Import**. Each file can be up to 30 seconds and 15 MB. **Cancel** stops the rest of a batch and keeps completed uploads.

To tag an existing sound, choose **Edit**. Its current tags are highlighted. Click a tag to add or remove it, or choose **Clear** to remove them all. Click **Save** to apply the changes. In either dialog, **New tag** lets you add a new name or several separated by commas.

## Duplicate checks

JohnBoard skips matching audio in the selected library, even if you rename the file or another member uploaded it to your Discord server. A batch still adds new sounds. Choose **Show** in the import report to find the original. Different sounds can share a filename. Edited or re-encoded audio can count as a different sound.

## Before testing

Server uploads are stored on the operator's host and shared across that server's voice channels. Only upload files you have permission to share. You can edit or delete your own clips. Favorites and recent plays stay local.

The desktop app sends a signed Discord identity proof to the operator's host over an encrypted connection. The host can see your IP address and Discord ID. Discord API access and refresh tokens stay on your PC. Private peer boards use direct connections that may reveal your IP address to peers.

## Settings and startup

Open the gear in the top right. The library dims while Settings is open. Select **Done**, press **Esc** or click the dimmed area to return. Your choices save automatically for your Windows account.

* **Start with Windows** opens JohnBoard quietly in the tray at sign-in. It defaults to on for new installations. The tray menu controls the same setting.
* **Check for updates at startup** checks GitHub once, 30 seconds after launch, even when JohnBoard starts in the tray. Turn it off to check manually.

Minimize and Close hide the window in the system tray. Click the tray icon once or right-click it and choose **Open JohnBoard** to return to the same view. The ZIP includes only the desktop app.

## Updates

Select **Settings → Check for updates** or use the tray menu to check anytime. When a newer version is available, **What’s new** appears above the soundboard. If JohnBoard is in the tray, open it to review the changes.

* **Full notes on GitHub** opens that release in your browser.
* **Later** dismisses the offer without downloading anything. Check manually or launch JohnBoard again to see it again.
* **Update & restart** downloads the version you reviewed, verifies its signature and restarts JohnBoard. You can cancel during the download.

Closing the window keeps JohnBoard running. To fully quit, right-click the tray icon and select **Quit JohnBoard**.

This is a test build. Report problems without posting credentials, callback URLs, private board codes or database files.
