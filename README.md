# Lilody 💜

Let your viewers pick the next song. Lilody brings requests from Twitch, Kick and YouTube into one Spotify queue and shows what’s playing on your stream.

**[Download Lilody for Windows](https://github.com/Lilith-exe/Lilody-Releases/releases/latest)**

## Changelog

### 2.2.0

- Added standalone support for Twitch and Kick. Youtube is a work in progress.
- Sign in to stream and optional bot accounts separately and choose which account sends replies.
- Redesigned and refined app ui
- Customise player scale and text size per layout, and drag transparent pop-out players by their empty space.
- Read release history under Settings → Changelog.
- Kick and YouTube connection failures now show more specific guidance.

## Get started

1. Download the **Windows x64 ZIP** from the latest release and extract the whole folder.
2. Open **Lilody.exe**. Keep the `app` and `runtime` folders beside it.
3. Follow **Setup Guide** to connect Spotify Premium, then choose direct chat for Twitch or Kick, or connect through Streamer.bot. Use Streamer.bot for YouTube while standalone YouTube is in testing.
4. Play something in Spotify and type `!sr` followed by a song name in chat.

Already using a desktop build? Exit it from the tray before opening the new copy. Lilody picks up your saved queue and settings.

## Run your stream

| When you want to… | Here’s how |
|---|---|
| Request a song | Type `!sr artist and song` or paste a Spotify track link after `!sr`. |
| See what's playing or coming up | Type `!np` or `!sq`. The **Commands** page lists the rest. |
| Change the order | Open **Queue**. Drag a song by its handle and drop it on the top or bottom half of another row. Click the bin beside a request to remove it. Songs already sent to Spotify stay in place. |
| Close submissions | Click the padlock on **Queue**. **Pause Queue** separately pauses sending requests to Spotify. |
| Add a player to OBS | In **Player Studio**, choose a layout and click **Copy Overlay Link**. Paste it into an OBS **Browser Source**. Keep Lilody running and capture Spotify audio separately. |
| Make the overlay easier to read | Adjust **Scale** for the whole player and **Text Size** for the lettering. Each layout remembers its settings. |
| Get a newer version | Open **Settings → Check for Updates**. If an update is available, Lilody asks before downloading and restarting. |

## Streamer.bot actions

The Windows ZIP includes **Lilody-Actions.sb** with all 14 commands. Import it into Streamer.bot, then open **Commands** in Lilody. Turn on **Handle In Streamer.bot** for the commands you want to manage there. Each switch includes that command’s aliases. The top switch changes them all. All switches start off.

For example, attach your VIP-only `!np` command and a channel-point reward to the same **Lilody → Now Playing** action. Either trigger runs the command and sends the reply through your bot account. Add your own triggers and permissions in Streamer.bot. The action handles the reply for you.

Without a WebSocket password, Lilody can listen to chat, but its built-in commands such as `!np` and `!sq` cannot post replies. For those replies, enable Authentication in Streamer.bot and enter the same password in Lilody. You can leave Enforce off for other tools that only listen.

### If something looks disconnected

Open **Connections** to check Spotify and Streamer.bot. For platforms using Streamer.bot, keep its WebSocket server running. For direct connections, check the stream and bot accounts in Lilody. For YouTube, select a broadcast with an active live chat.
