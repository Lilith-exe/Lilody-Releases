<div align="center">

<img src="assets/branding/banner.svg" alt="Lilody" width="100%">

<h3>The one-stop Spotify companion for streamers.</h3>

<p>
  <a href="https://github.com/Lilith-exe/Lilody-Releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Lilith-exe/Lilody-Releases?style=for-the-badge&color=B9E9C5&labelColor=1B1E23&label=Latest"></a>
  <a href="https://github.com/Lilith-exe/Lilody-Releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/Lilith-exe/Lilody-Releases/total?style=for-the-badge&color=C6B2F1&labelColor=1B1E23&label=Downloads"></a>
  <img alt="Windows 64-bit" src="https://img.shields.io/badge/Windows-x64-C6B2F1?style=for-the-badge&labelColor=1B1E23&logo=windows&logoColor=white">
</p>

<p>
  <a href="https://github.com/Lilith-exe/Lilody-Releases/releases/latest"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#set-up">Set up</a> &nbsp;·&nbsp;
  <a href="#chat-commands">Commands</a> &nbsp;·&nbsp;
  <a href="#show-whats-playing">Player</a> &nbsp;·&nbsp;
  <a href="#support">Support</a>
</p>

<p>
  <img alt="Twitch" src="https://img.shields.io/badge/Twitch-9146FF?style=for-the-badge&logo=twitch&logoColor=white">
  <img alt="Kick" src="https://img.shields.io/badge/Kick-53FC18?style=for-the-badge&logo=kick&logoColor=black">
  <img alt="YouTube" src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white">
  <img alt="Spotify" src="https://img.shields.io/badge/Spotify-1DB954?style=for-the-badge&logo=spotify&logoColor=white">
  <img alt="Streamer.bot" src="https://img.shields.io/badge/Streamer.bot-2D1A4A?style=for-the-badge&logoColor=white">
  <img alt="OBS" src="https://img.shields.io/badge/OBS-302E31?style=for-the-badge&logo=obsstudio&logoColor=white">
</p>

</div>

---

## Playlists, statistics and announcements

Open **Statistics** to see accepted requests and the most requested songs, artists and viewers by period. Totals cover requests retained in this profile. **Settings > Announcements** controls periodic song-request reminders per chat. The default is off. When enabled, the default interval is 30 minutes with at least 10 other messages. Streamer.bot waits for an eligible incoming message before sending. Activity-based reminders on direct Kick require the updated relay.

## What you get

- **One queue for every chat.** Twitch, Kick and YouTube requests all sharing the same queue.
- **Your Spotify, your rules.** Easily configurable permissions and settings to make the experience how you want it.
- **A player that fits your stream.** Three customisable layouts for OBS (Mini, Stream Bar and Portrait), plus a pop-out widget for your desktop.
- **Moderation built in.** Reorder or remove requests, blacklist artists, songs and specific tracks, and open/close requests at any time from the app or from chat commands.
- **Chat commands for you and your mods.** Skip, pause, jump a song to the front, and more.

## Before you start

- Windows, 64-bit.
- **Spotify Premium**, with Spotify open on the device you stream from.
- A Twitch, Kick or YouTube channel.
- **Streamer.bot** is optional. You can hand commands over to Streamer.bot from the **Commands** page and import the provided **Lilody-Actions.sb** to fit Lilody into your current workflow.

<sub>Note: YouTube can currently only be signed into through a Streamer.bot connection. This only applies to signing in. Commands can still be handled by the Lilody app.</sub>

## Set up

1. Download the **Windows x64 ZIP** from the [latest release](https://github.com/Lilith-exe/Lilody-Releases/releases/latest) and extract the whole folder.
2. Open **Lilody.exe**. The **Setup Guide** starts on its own.
3. Follow its five steps:
   1. **Spotify app.** Create a free app in the Spotify Developer Dashboard. The guide gives you the redirect URL to paste in.
   2. **Connect.** Paste your Client ID and sign in to Spotify.
   3. **Streamer.bot.** Set it up, or skip it for now.
   4. **Platforms.** Sign in to the accounts you want to use Lilody with.
   5. **Finish.**

You can reopen the Setup Guide from the sidebar whenever you like.

## Chat commands

### For everyone

| Command | What it does |
|---|---|
| `!sr <song and artist> or <Spotify link>` | Request a song. Also `!songrequest`. |
| `!default` | Moderators can schedule the default stream playlist after the current song and all requests. Use `!default status` or `!default cancel`. |
| `!playlist <alias> now/after` | Moderators can start a saved playlist immediately or wait for requests to finish. Example: `!playlist puzzle-night after`. |
| `!search <title or artist>` | Pick from up to four Spotify matches. Reply with the result number to request it or 5 to cancel. On Kick, use `!pick 2` for result two or `!pick 5` to cancel. Choices expire after 60 seconds by default. Search and selection use the same ownership switch and require a channel ID. |
| `!commands` or `!help` | Browse available commands by page. Type `!sr help` for usage, aliases and an example. |
| `!link` | Get the Spotify link for the current track. |
| `!ytlink` | Find the current recording on YouTube using the stream channel's saved YouTube sign-in. A match requires a matching artist Topic upload, title and duration. |
| `!blacklist song` or `!blacklist link` | Moderators can block the current song and artist, or just the exact Spotify track. Use `!blacklist confirm` within 60 seconds or `!blacklist cancel`. The desktop player and pop-outs also have a blacklist control. |
| `!sq [page]` | Show the upcoming requests. Also `!queue` and `!q`. |
| `!np` | Show what's playing and who requested it. Also `!nowplaying`. |
| `!wrongsong <song and artist> or <link>` | Swap your most recent waiting request for a different song. Also `!ws`. |

### For moderators

| Command | What it does |
|---|---|
| `!play`, `!pause`, `!skip` | Control Spotify playback. |
| `!playnext <song or queue number>` | Move a waiting song to the front, or request one straight to the front. Also `!pn` and `!next`. |
| `!remove <queue number>` | Remove a waiting request. Also `!rm`. |
| `!sqclear` | Clear every waiting request. Also `!qc`. Songs already sent to Spotify stay queued. |
| `!srclose` / `!sropen` | Close or open requests. |
| `!sroff` / `!sron` | Pause or resume sending requests to Spotify. Requests keep arriving while it's off. |

<sub>COMING SOON: Open **Commands** to change who can use each command, its cooldowns and its aliases.</sub>

## How requests reach Spotify

Requests wait in Lilody's own local queue, so you can reorder or remove them freely. This also helps stability by avoiding triggering Spotify's rate limiting. Shortly before the current song ends, Lilody sends the next request to Spotify's queue. If Spotify has songs of its own queued, those may play first.

If you'd rather listen to your own music for a while, turn off **Send to Spotify** on the **Queue** page. Requests keep arriving and wait for you.

The queue will persist across sessions.

## Run your stream

- **Queue.** Drag a request by its handle to reorder it, or click the trash to remove it. **Accept requests** opens and closes submissions, and **Send to Spotify** pauses and resumes playback of requests.
- **Blacklist.** Block an **Artist**, a **Song** by an artist, or a specific Spotify **Link**. Add a reason to show in chat. Click an entry to edit it, or to add more Spotify links for other versions of the same song.
- **Connections.** Check Spotify, Streamer.bot and each chat platform at a glance. Each platform can be set up as standalone or via Streamer.bot independently of each other. Dedicated bot accounts can be logged into from here which will be used by Lilody to send any messages to chat. The status dots in the top corner show the same thing from any page.

## Show what's playing

**Player Studio** is where the player is designed.

1. Choose a layout: **Mini**, **Stream Bar** or **Portrait**.
2. Click **Copy OBS link**.
3. In OBS, add a **Browser Source**, paste the link and use the size Player Studio suggests.
4. Keep Lilody running, and capture Spotify's audio separately in OBS.

Prefer to keep it on your desktop? **Pop out** opens a small player you can drag anywhere.

Each layout remembers its own settings:

| Setting | What it changes |
|---|---|
| **Scale** | The size of the whole player. Use this rather than stretching the source in OBS. Stretching in OBS can cause the text to blur. |
| **Text size** | Adjusts the scale of the text. |
| **Opacity** | Adjust how transparent the whole player is. |
| **Accent colour** | The colour of the progress bar and highlights. |
| **Transparent background** | Removes the card so the text sits straight over your scene. |
| **Show requester** | Shows who requested the song on the player. |
| **Width** | Stream Bar only. Adjusts the width of the bar. |
| **Fade when paused** | Stream Bar only. When paused, the bar will fade from the screen. |

## Streamer.bot (optional)

If you want to integrate Lilody into your current Streamer.bot workflow or if you want to connect YouTube.

1. In Streamer.bot, start the **WebSocket Server** (Servers/Clients → WebSocket Server). The defaults are `127.0.0.1`, port `8080`, endpoint `/`. Turn on **Auto Start**.
2. To let Lilody reply in chat, turn on **Authentication** in Streamer.bot and enter the same password in Lilody. Without one, Lilody can read chat but its commands can't reply.
3. Test the connection and finish setup.

Save a Spotify playlist link or URI in **Queue → Playlists**. The default playlist and aliases are saved per profile. Automatic playback must be enabled for a scheduled return. Lilody requests Spotify shuffle on the playback device when the saved playlist takes over. Requests added before the handoff take priority. A paused track waits for playback to resume. An immediate start can replace the current song and keeps waiting requests, but is held if a request is already being sent to Spotify. If Spotify loses the device or a start is uncertain, use `!playlist status` to check before rearming.

To manage commands from Streamer.bot instead, import **Lilody-Actions.sb** from the ZIP (22 callable actions), open **Commands** in Lilody and turn on **Handle in Streamer.bot** for the commands you want. By default, Lilody handles every command. Each action can then be setup through Streamer.bot the same as any other and integrated into existing permission systems and reward systems.

For delegated search, bind **Search Spotify** to `!search` and **Select Search Result** to `!pick`. Both use the **!search · !pick** switch. Supply `lilodyChannelId` if your trigger does not provide the stream channel ID. **Command Help** serves both `!commands` and `!help`. Blacklist confirmation requires a moderator or broadcaster identity.

## Troubleshooting

| What you see | What to try |
|---|---|
| "Open Spotify on a device first" | Start Spotify on your computer and play something. |
| Requests aren't reaching Spotify | Check **Send to Spotify** is on, and turn off Spotify's repeat-track mode. |
| A platform shows a grey or red dot | Open **Connections** and sign in again. |
| Chat is quiet through Streamer.bot | Make sure Streamer.bot is running with its WebSocket server started. Ensure authentication is setup correctly. |
| YouTube isn't picking up chat | Select a broadcast with live chat turned on. |
| The overlay text looks blurry | Resize with **Scale** in Player Studio instead of stretching the OBS source. You may have to re-add the browser source to reset the overlay. |

## Updates

Open **Settings** and choose **Check for updates**. Lilody asks before it downloads and restarts, and keeps your queue and settings.

<details>
<summary><b>Changelog</b></summary>

<br>

<!-- lilody-changelog:start -->

### Latest

### v2.7.1
- Fixed Twitch song searches through Streamer.bot that could ask for a channel and viewer ID. Viewers can now use !search and reply with a number to queue their choice.
- Updated the Streamer.bot actions to look up the Twitch broadcaster when a trigger omits the channel ID. If Streamer.bot handles your commands, import the updated Lilody-Actions.sb.

### v2.7.0
- Added Chat tools and Rewards sidebar groups. Each opens with a chevron and keeps its pages together.
- Added themes for the desktop app, pop-out players and OBS overlays.
- Added per-command viewer groups and exemptions for cooldowns and per-viewer request limits. Streamer.bot handles permissions for commands it owns.
- Added optional song tokens with earning rules, viewer balances, a leaderboard and rewards that can require approval. Tokens are off by default and ordinary song requests stay free.
- Added Alternative Requests to map Twitch and Kick rewards to a song request, a priority request or a skip. Reconnect the Twitch stream account once for standalone redemptions. Standalone Kick redemptions require the updated relay.
- Added a Frequently Skipped list with skip counts and actions to blacklist or dismiss each track.
- Added playlist curation from request history and moved saved playlists to a Queue tab.
- Added profile backup and restore. Request and announcement settings now save automatically.
- Grouped commands by type and moved the Setup Guide into Settings, with a shortcut from Connections.

### v2.6.0
- Added YouTube and YouTube Music song requests. Lilody matches music links to Spotify and offers up to three choices for ambiguous matches. No YouTube sign-in is needed.
- Added an Allow YouTube song links toggle in Settings > Song Requests. It is on by default.
- Amazon Music and Apple Music links do not work yet. Support for both is planned.

### v2.5.0
- Added saved Spotify playlists with editable aliases and a default stream playlist. Moderators can start a playlist immediately or shuffle it after the request queue finishes.
- Added a Statistics page with period comparisons, request charts, top requesters, songs and artists.
- Added optional chat announcements with custom text, timing and minimum chat activity. Announcements are off by default. With the current direct Kick relay, set minimum messages to 0 for time-based reminders.
- Added playlist commands to the Commands page and the Streamer.bot action pack. Import the updated Lilody-Actions.sb to use the new actions.

### v2.4.0
- Added Settings → Song Requests to customise maximum song length, queue size, waiting requests per viewer, and per-viewer and whole-chat command cooldowns.
- Added optional duplicate detection by song title and artist to catch alternate Spotify uploads.
- Added !commands and !help to browse available commands. Type !sr help for usage, aliases and an example.
- Added !link for the current Spotify track and !ytlink to look for a matching recording using the connected YouTube account.
- Added a blacklist shortcut to the desktop player and pop-outs. Moderators can also use !blacklist song or !blacklist link in chat, then confirm before the track is blocked.
- Added Streamer.bot controls for the new commands and six callable actions covering Spotify search, result selection, command help, song links and blacklisting. Import the updated Lilody-Actions.sb to use them.

### v2.3.0
- Added interactive Spotify search in chat. Use !search to find a song and choose which result to request.
- Improved request history to record removals, track changes after a skip request, and changes near the expected end of a song.

### v2.2.1
- Added an automated check for updates on app open
- Added automatic version bumps and versioned changelog history

### v2.2.0
- Added standalone support for Twitch and Kick. Youtube is a work in progress.
- Sign in to stream and optional bot accounts separately and choose which account sends replies.
- Redesigned and refined app ui
- Customise player scale and text size per layout, and drag transparent pop-out players by their empty space.
- Read release history under Settings → Changelog.
- Kick and YouTube connection failures now show more specific guidance.

<!-- lilody-changelog:end -->

</details>

## Support

Lilody is made by one person, and every bit of feedback and support helps it keep growing. 💜

<p>
  <a href="https://github.com/Lilith-exe/Lilody-Releases/issues"><img alt="Send feedback" src="https://img.shields.io/badge/Send_feedback-C6B2F1?style=for-the-badge&labelColor=1B1E23&logo=github&logoColor=white"></a>
  <a href="https://ko-fi.com/lilith_exe"><img alt="Support on Ko-fi" src="https://img.shields.io/badge/Support_on_Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white"></a>
  <!-- Website: uncomment when it's live.
  <a href="https://YOUR_WEBSITE"><img alt="Website" src="https://img.shields.io/badge/Website-B9E9C5?style=for-the-badge&labelColor=1B1E23&logoColor=white"></a>
  -->
</p>

Found a bug or have an idea? [Open an issue](https://github.com/Lilith-exe/Lilody-Releases/issues). I always read new ideas and do what I can.

<!-- Socials: uncomment and fill in the ones you use.
<p>
  <a href="https://twitch.tv/YOUR_NAME"><img alt="Twitch" src="https://img.shields.io/badge/Twitch-9146FF?style=flat-square&logo=twitch&logoColor=white"></a>
  <a href="https://youtube.com/@YOUR_NAME"><img alt="YouTube" src="https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white"></a>
  <a href="https://bsky.app/profile/YOUR_NAME"><img alt="Bluesky" src="https://img.shields.io/badge/Bluesky-0285FF?style=flat-square&logo=bluesky&logoColor=white"></a>
  <a href="https://discord.gg/YOUR_INVITE"><img alt="Discord" src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white"></a>
</p>
-->

---

<div align="center">

Made with 💜 by **Lilith.exe**

<sub>Lilody is an independent project. It isn't affiliated with or endorsed by Spotify, Twitch, Kick, YouTube, OBS or Streamer.bot. All names and logos belong to their owners.</sub>

</div>
