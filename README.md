<p align="center"><img src="images/icon.png" width="96" alt="ARKFGF"></p>

<h1 align="center">ARKFGF Player Tools</h1>

<p align="center">
  English | <a href="README-zh.md">中文</a>
</p>

<p align="center">
  A free Windows toolbox for ARK: Survival Evolved (ASE) and ARK: Survival Ascended (ASA) players.<br>
  <a href="https://arkfgf.com/en/download"><b>Download</b></a> ·
  <a href="https://arkfgf.com/en/link">About</a> ·
  <a href="https://arkfgf.com/en/rooms">P2P lobby</a> ·
  <a href="https://arkfgf.com/en/ase/servers">Server list</a>
</p>

> This repository only hosts installers and release notes. The source code is not public.

![A P2P room in Player Tools: rates, mod list, QQ group and the join button](images/link-room.png)

## What it does

- **P2P rooms**: join servers whose owners have no public IP. Player Tools punches a direct peer-to-peer connection between you and the server; game traffic never goes through a relay
- **Server list**: the same list as [arkfgf.com/ase/servers](https://arkfgf.com/en/ase/servers), servers with a public IP you can join directly, starting with the ones you've joined or starred. Read other players' comments and post your own after signing in
- **Wipe alerts**: subscribe to a server and get a desktop notification a day and an hour before it wipes, and when it starts a new world
- **Sync mods before joining**: ASE server and room pages show how many of the server's mods you already have. One click has Steam subscribe to the missing ones and download them in the background, with the size left shown, so you don't sit waiting for downloads after joining
- **Player portal**: the owner's announcements, rules and guides, server settings and shop, plus your own points once signed in
- **Game commands**: a command library, item and creature lookup, and admin commands typed straight into the game console
- **ASE version switching**: download the differences once, then switch between Snail Aquatica (361) and Wildcard Original (358) in one click
- **Graphics**: pick individual tweaks and mix them yourself, each with its side effects explained, and always reversible
- **Clicker · Crosshair**: a hotkey-toggled auto clicker that clicks repeatedly or holds a key and pauses when you leave the game, plus a crosshair at the center of the game window in the style and color you pick
- **Chinese localization**: apply or restore the community translation for ASE, or install bilingual item and creature names and Chinese fonts for ASA on Steam
- **Painting Studio** — create, tile, export and import designs locally

## Download and install

Download from [arkfgf.com/download](https://arkfgf.com/en/download) (mirrors are available if GitHub is slow for you) or from this repository's [Releases](https://github.com/TBro1998/ArkPlayerTools/releases).

| File | Description |
| --- | --- |
| `ArkPlayerTools-<version>-windows-x64-setup.exe` (recommended) | Installer: the "Join / Open with Player Tools" buttons on the website open the app directly, and it tells you when an update is available |
| `ArkPlayerTools-<version>-windows-x64-portable.zip` | Portable: unzip and run, nothing written to the registry; the website can't open it and it doesn't update itself |
| `SHA256SUMS.txt` | Checksums for verifying the downloads |

- Requires 64-bit Windows 10 / 11
- The installer isn't code-signed yet, so Windows Defender or SmartScreen may warn about it or block it. Check the file against `SHA256SUMS.txt`, or start with the portable version
- The installed version checks for updates on start. When "New version" appears in the title bar, click it to update. If the download is slow, pick another mirror in the update dialog; by default it tests them and uses the fastest

## Joining a server

### P2P rooms

1. Pick a room in the [P2P lobby](https://arkfgf.com/en/rooms), or click "Join with Player Tools" on a room page
2. Click "Sign in with Steam". Starting with v0.5.3, Player Tools opens the Steam window directly if you're signed in to the client. Check your account and click "Sign in". If you're signed out or the client can't be opened, finish signing in through your default browser. If an older version prompts you to get a new app to open the Steam link, update Player Tools or exit Steam from the system tray and try again. Player Tools never sees your password
3. Click "Join" and wait for "Connected directly", then click "Play". Player Tools adds the server to your Steam favorites and starts ARK
4. In the game's main menu, open "Join ARK", switch to "Favorites" and join the server

You can also add the address shown in Player Tools (usually `127.0.0.1:27015`) under Steam's "View → Game Servers → Favorites" yourself and join it from the in-game favorites list. Join from the list **in the game**: clicking "Connect" in Steam's favorites window fails with "Unable to query server info for invite", because ARK servers don't support that.

**ASA servers**: servers marked "Survival Ascended (ASA)" can't be joined from Steam favorites or the in-game list. Once Player Tools shows "Connected directly", click "Copy command" (for example `open 127.0.0.1:7777`), start ASA, press Tab in the main menu to open the console, paste and press Enter. A room can hold both ASE and ASA servers; joining once connects you to all of them.

If ports such as 7777, 7778 or 27015 are already taken on your computer, Player Tools switches to other ports automatically (for ASA, use the port in the command it shows).

### Server list

Starting with v0.4.11, if the IPv6 connection drops while loading “All servers” in ASE or ASA, Player Tools automatically retries once over IPv4. Your search, filters and page stay in place. If the connection still fails, click “Retry”.

"Servers" at the top lists servers with a public IP that you join without a P2P room. Switch between ASE and ASA. Filters and sorting match the website: filter by map, region, mode, XP rate, password, free slots, plugins, mods and more, sort by players, comments, rates or newest, and search names, maps and mods.

The list has three tabs, “My servers”, “Wipe alerts” and “All servers”. On builds with an ASE / ASA switch in the top bar, each tab shows the selected game and each game remembers its own filters. “My servers” opens first and lists servers you joined through Player Tools (by launching the game, adding a Steam favourite or copying an address or command) plus the ones you starred with ☆. It keeps up to 50 servers across both games. Starred ones stay and the rest are ordered by most recently joined. Each row shows the current player count, opens the owner's player portal if available, and lets you unstar the server or remove it. Switch to “All servers” to search, filter and sort.

- ASE: close ARK first and click "Enter game" to launch and connect through Steam. You can also click "Add to favourites" and join later from "Join ARK → Favorites". To add a server manually in v0.4.4 or later, click "Copy address" and paste the `IP:query port` into Steam under "View → Game Servers → Favorites".
- ASA: copy the command shown (`open IP:port`), press Tab in the game's main menu to open the console, paste and press Enter
- Mods (ASE only): the server page shows how many of its mods are already on your PC and how much is left to download. Click "Sync mods" and Steam subscribes to the missing mods and downloads them in the background (Steam must be open and signed in). Each mod is marked "Ready", "Downloading" and so on, and Steam's Downloads page shows the progress too. Room pages work the same way. The first time the game starts after the download, it still takes a moment to install the mods
- Player counts: for Survival Evolved servers, arkfgf.com counts the player list the server makes public, leaving out entries it considers fake; servers whose list can't be read show "?". The server details show the list, with suspected fake players in red
- Comments are the same ones shown on the website. Anyone can read them; sign in with Steam to post, and only the author can delete a comment
- "Open with Player Tools" on a server page at arkfgf.com opens that server in the app
- Wipe alerts: servers whose owners set a wipe schedule in ARK Server Commander show the next wipe time, and servers that recently started a new world are marked "Fresh". Click the bell next to a server's name to subscribe: Player Tools shows a desktop notification a day and an hour before the wipe and when the server starts a new world, and clicking it opens the server. Your subscriptions are under "Wipe alerts" at the top of the list. You can also click "Subscribe in Player Tools" in the wipe calendar or on a server page at arkfgf.com. Subscriptions stay on your PC and need no sign-in; alerts only appear while Player Tools is open

### Player portal

Compatible portals follow the ASE / ASA selector and remember the last page for each game. In a browser, open `/ase` or `/asa` at the host’s portal address. Join your ASA server, enter your EOS ID in your profile and confirm the private code sent in game. Once your save has synced, you can view your survivor and tribe in 3D while online.

**Joining and game favourites.** Find your map under Servers on the portal home page. For a public ASE server in a browser, quit ARK, click **Enter game** and allow the browser to open Steam. In supported versions of Player Tools, click **Enter game / Add to favourites**, then choose either action at the bottom of the window. If ARK is already running, add the server and open **Join ARK → Favourites**. For a room, wait for a direct connection first. For a public ASA server, click **Copy command**, press Tab on the main menu, paste and press Enter.

**Community chat.** Sign in with the same Steam account you use in game. Portals with automatic map detection show your survivor name in chat and your Steam name as secondary profile information. With Player Portal 0.6.22 and Commander 0.4.13, you can use the shop and read and send messages on your last known map while offline or transferring. The roster refreshes every 30 seconds. The portal switches when it detects your new map. Join the game for events, draws and in-game delivery. You can read chat while the save syncs. If you see a chat cooldown, send your message again once your survivor name appears. General spans maps. Tribe channels are specific to each server and tribe. In the portal and in-game overlay, type up to 100 characters on one line and press Enter to send. On versions with Members, you can send direct messages and block or unblock players. Use the portal to reply, mention, search, recall, share photos and emoji, or link items from an available shop. Click the bell for Do not disturb.

Enable Show in game and select a channel and corner. In windowed or borderless mode, press **F6** to type and PgUp or PgDn to scroll by default. Click the key next to Show in game, then the keyboard button for chat input or either scroll direction. For example, record **Ctrl+Enter** to open chat. Older versions offer a list of keys.

Switch channels with an empty draft. Press Enter alone to send and Esc to return. The shortcut works during Do not disturb. Portal chat runs independently of ARK chat. Use ARK chat for game commands.

**Chat commands.** When the host shares commands, open Chat commands in the portal to read the list and descriptions. Join the server and close game chat. Click Select, check the game and command at the bottom of Player Tools, then click Fill game chat. Add any arguments in ARK and press Enter to send. In a browser or older app, copy the command and paste it into game chat.

**Sell from inventory.** With Game inventory enabled and TBroMarket 1.3 installed, join an ASE map, dismount and put away equipment. In My items → Game inventory → Sell from inventory, search for items, select stacks and confirm the quantity and total price for each. Cryopod creatures before selling. Buyers claim the filled pods and release the creatures themselves.

**Cross-map Element transfers.** With the shared wallet enabled and TBroMarket 1.3 or later installed, join an ASE map, dismount and close game chat. In Player Portal → Player market, select 100, 500 or 1000 or enter an amount. Check `/deposit amount` at the bottom of Player Tools and click Deposit in game. Check game chat for the result and verify your wallet balance. Join another participating map in the same portal and click Withdraw in game.

Player Tools displays the portal website hosted by the server owner. Use the refresh button beside the portal name to load updates. The owner chooses which shops, activities and markets to enable.

When the owner runs a player portal, "Portal" at the top shows the announcements, server status, rules and guides, a summary of each server's settings and the shop. For a P2P room the portal appears once you have joined and see "Connected directly". For a public server you joined from the Server List in Player Tools ("Join game", "Add to favorites", or copying its address or command), Player Tools recognizes the server while the game is running and opens its portal, with the shop set to the server you are on. You can also click "Open with Player Tools" on its arkfgf.com page or paste the address the owner gave you.

**Buy items or claim kits in one click.** This requires Player Tools 0.3.1 or later and portal 0.6.15 or later. Join the matching server and close in-game chat. Open an item or kit, check the price and quantity, then click "Buy in game", "Claim kit" or "Buy kit uses" at the bottom of Player Tools. After buying uses, click "Claim kit" to redeem one. Player Tools switches to ARK, presses Enter to open chat, enters the command and sends it. Check the result in game. In a browser or when the buttons are missing, copy the command and paste it into game chat.

Click the portal name at the top left to switch portals or paste an address. If the host leaves the name blank, it shows the first server's name, falling back to the address. Hover over an entry to see its address.

Open your profile to see your survivor and tribe map. Player Tools 0.2.6 and later support 2D map backgrounds and ASE 3D textures on older portals.

Use HTTPS to protect sign-in and chat. Copy the full link from the host, including the certificate fingerprint (#tls-sha256=). If the fingerprint has changed, reopen the portal from the server details, get a fresh link from the host or rejoin the room. Once the new link loads, Player Tools merges older entries for the same portal. If the certificate has expired or is not valid yet, check the clock on your PC and ask the host to check the server clock and certificate.

Shops and rewards use locally scanned item, creature and mod icons when available, with ARK Wiki as a fallback. Icons refresh when scanning finishes. Turn on the in-game overlay to choose a chat channel and a screen corner.

Switch Steam accounts in the Player Tools header to switch portal accounts. If you are signed in to Player Tools, you are signed in to supported portals automatically and can see your points in the shop. The portal only receives an identity token that is valid for that portal, never your arkfgf.com sign-in.

Blue tiles highlight items you can buy or claim. Grey tiles show a points shortfall, a level requirement or a kit restriction. Levels come from the current map’s save. The game checks permission groups.

Choose **Open in browser** to sign in automatically on supported HTTP and HTTPS portals. Player Tools and the browser must use the same network connection. If the browser is already signed in, it keeps the current account. HTTP sends login data in plain text.

On slower connections, the button shows a progress indicator. If automatic sign-in fails, check Player Tools or the portal for details. Reopen the portal from Player Tools to retry, or sign in with Steam on the portal.

## Game tools

The tools under "Game tools" work without joining a room.

**Show Player Tools in game.** Keep Player Tools running and press **F3** in game or in another app to return to your current page, even when minimised. Click the title bar key to change it or uncheck Enable global shortcut. Player Tools remembers your choice. If you see **!**, click the key for details, then choose a different key or free it up and retry.

**Record a shortcut.** Click the keyboard button, press up to three keys together including modifiers, then release them to save. Try **K**, **J+K** or **Ctrl+Shift+K**. Click again or switch windows to cancel. Use separate shortcuts for the main window, chat input, scrolling, auto clicker, favourite command and Import CCC. Older builds offer an F1–F12 list or a direct F3 toggle.

If the top bar shows **ASE / ASA**, choose your game there. Player Tools remembers this choice for Graphics, Commands, Items & creatures, the console key in Input settings and the server list. Mixed rooms show servers for your game first. Compatible player portals open the selected game. Click the connection at the bottom to return to your room or server.

- **Display & controls** contains Auto-clicker, Crosshair and Graphics. ASE also has Game filters. Expand “Game folder & setup” for ReShade settings.
- **Game reference** is the second group from v0.4.6 onward. From v0.4.7, it lists Game maps, Item guide, Creature guide and Mission rewards for both games.
- **Game management** includes Game version, Mod manager and Translation for ASE. Search mods by name or ID. Bulk unsubscribe applies to checked items in the current results. Select ASA for experimental In-place update and, from v0.4.15, the bilingual patch.
- **Single player / admin** contains Commands and Input settings. In v0.4.6 and earlier, Items & creatures is also here. Open Input settings to manage admin logins, favourites, hotkeys and how commands are sent.

### Item guide and Creature guide

From v0.4.7, open Game reference and search by English name, Chinese name or class. Open an entry to copy its class and blueprint path or select Admin commands to generate a spawn command. Anyone can browse the guides.

- **Item guide (ASE / ASA)** After the local scan, check weight, engrams, equipment, consumable effects or structure stats. Under Recipe, set a target quantity and expand subrecipes to calculate batches, yield, material amounts and known weight. Sources links to drops, supply crates and Genesis missions. Uses shows recipes and related entries.
- **Creature guide (ASE / ASA)** Look up stats, growth, equipment, food, breeding, weight reduction and loot. Adjust level, weapon damage and rates to estimate knockout, feeding and maturation. Local blueprints and built-in data cover different species. Special taming methods, server settings and mods can affect results.
- **Distribution (ASE / ASA)** Open Game maps from a creature or resource and switch installed maps to see possible spawn areas or resource nodes.
- **ASA features** Open Traits on a creature to search by name or effect, compare three tiers and plan five slots within stack limits. Follow the Gene Scanner or Gene Storage links for recipes. Buildings such as Stone Wall list their alternate forms.

### Inheritance simulator and mutation calculator (ASE / ASA)

From v0.4.7, choose ASE or ASA, open **Game tools → Game reference → Creature guide** and select **Breeding** on a creature.

- **Inheritance simulator** For ASE, enter each parent’s combined points including existing mutations. For ASA, enter base and mutation points separately. Exclude manual levels and imprinting in both games. Choose High, Low or Either for each stat. Check the level range and the chance of meeting all goals, or simulate one offspring.
- **Mutation calculator** For each parent, add both sides of its ancestry counter. Enter each total and choose a target stat to see mutation odds, the chance of also meeting inheritance goals and the estimated number of births. Blank fields count as zero. Adjust Include oxygen and, for ASE, Include speed to match the species. Speed points count toward level but usually give no movement speed gain.
- **ASA traits** Under Breeding traits or Traits, choose Robust, Frail and Mutable tiers for each parent. Both calculators use the same inputs for the current creature. Open Rules and assumptions to review the estimates and limits.

### Mission rewards (ASE / ASA)

Open **Game tools → Game reference → Mission rewards**. ASE covers 72 missions from Genesis 1 and 2. From v0.4.7, the list includes 55 Genesis 1 missions for ASA. Both games support filtering by difficulty (Gamma, Beta or Alpha). Search by English or Chinese mission name, or enter an item such as “Rex Saddle” to find missions. Mission pool matches appear first. Select **Show full reward pools** to see other possible items and expand **Shared pool** for rewards common to several missions.

The built-in list shows quantities, quality, blueprint settings and hexagons from the game files. Weights affect selection. Actual rewards depend on server settings. Some missions still need in-game verification, as indicated in the tool.

### Game maps (ASE)

Starting with v0.4.0, choose ASE and open **Game tools → Game reference → Game maps** (under Display & controls in older builds). Player Tools reads installed official maps and compatible Workshop maps from the local Steam installation. Use the refresh button beside the map selector to rescan after installing or updating a map.

- Search Nodes in English or Chinese. Choose metal deposits, oil veins, water veins or gas veins to find specific locations. Search for materials such as rare flowers, sap, gems, element ore or ambergris to see possible sources including byproducts. Harvests depend on the tool or creature used. Counts show source instances. An asterisk means the map samples dense sources by area.
- Starting with v0.4.2, **Dense harvests** starts collapsed at the bottom of the list. Expand it or search for berries, seeds, stone, flint, wood, fiber, thatch or any material marked with an asterisk. **Show listed nodes** selects only visible entries. Collapsing the group keeps selected nodes on both maps.
- Starting with v0.4.5, use **Explore** to toggle artifacts, loot crates and explorer notes separately. Click coordinates to center the map or hover over a diamond for latitude, longitude and height. Crates show possible spawn points. Notes include dossiers. A zero means the local scan found no locations for that category.
- Scroll to zoom, drag to pan and click to save a pin locally for that map. Select resources and hover over a node to see latitude, longitude and height. Under Dinos, search by English or Chinese name or class, then select a species to see possible spawn areas in red. Server settings, mods and harvesting affect what you find in game.
- From v0.4.9, **Solo tracking** is called **Live tracking**. Enable it in a single-player or multiplayer world to try to locate your character and select the matching installed map. Drag the map to pause following and click **Follow player** to resume. We read a stationary character’s coordinates on a Ragnarok server using ASE 361.8. Tracking while moving and ASE 358 still need in-game verification. If tracking is unavailable, turn it off and import CCC.
- For ASE Live tracking, launch with **No BattlEye** in Steam for single-player or servers that allow it. With BE enabled, turn off Live tracking and use **Import CCC**.
- From v0.4.12, turn off **Live tracking**, select your map and close in-game chat and the console. Click **Import CCC** to switch to ASE, run `ccc` in the console and center the map on the position and heading copied to the clipboard. Each click updates the arrow once and leaves the game in focus. If no new coordinates arrive, check your ASE console key. In v0.4.11 and earlier, run `ccc` manually in the game console before clicking **Import CCC**.
- From v0.4.13, **Import CCC hotkey** defaults to Off. Select the map and turn off tracking. Click the keyboard button to record a shortcut, avoiding the ASE console key. Click × to disable it. Older builds offer an F1–F12 list. Close chat and the console in ASE. Press once per update while in game. This works independently of **Auto-import CCC**.
- Turn on **Minimap** in windowed or borderless mode. Settings control the corner, zoom, opacity and shape. If you enable **Auto-import CCC**, the minimap checks new clipboard coordinates while ASE has focus. Run `ccc` for each update. The time shows the last import.

### Game maps (ASA)

Starting with v0.4.2, choose ASA and open **Game tools → Game reference → Game maps** (under Display & controls in older builds). Player Tools reads maps for The Island, Scorched Earth, Aberration, Extinction, Genesis and Dragontopia from the local Steam installation. Scroll to zoom, drag to pan and click to save a pin. If you see a grid, you can import a north-up PNG, JPEG or WebP image spanning 0–100 on both axes.

From v0.4.3, choosing a map scans its installed level files. We verified the layers on The Island. Coverage on other maps depends on the data available in your installation. If only the map image appears, install the corresponding map in Steam and click the refresh button beside **Local map**.

- Under **Nodes**, select metal, crystal, obsidian, oil or pearls. Hover over a node for coordinates. Expand **Dense harvests** or search directly for common materials.
- Under **Dinos**, search by name or class and click a creature to see possible spawn areas in red. You can display these alongside resource nodes. Settings, mods and harvesting affect what you find in game.
- Starting with v0.4.5, use **Explore** to toggle artifacts, loot crates and explorer notes. Click coordinates to center the map or hover over a diamond for latitude, longitude and height. Crates show possible spawn points. Coverage varies by the ASA map files installed locally.

- Launch ASA with **No BattlEye** in Steam and enable **Live tracking** in single-player or on a server that allows it. Drag to pause following and click the coordinates to resume. Use windowed or borderless mode for the minimap.
- With BattlEye (BE) enabled, live tracking is unavailable. You can still view resource nodes, creature spawn areas and map pins.

### Game commands

![Game commands: command library, items and creatures](images/link-gamecode.png)

- **Command library**: browse by category or search for commands such as fly, god mode, gear kits, taming, teleport, weather, kick and ban. Click a tile in the grid to see the description and fill in parameters in a floating panel. Click the same tile again or press Esc to close it. Commands that delete things or affect other players are marked "Dangerous" and ask for confirmation
- **Items and creatures**: search items and creatures by English or Chinese name (with icons and categories), choose quantity, quality, blueprint and target player, or level and tamed/wild, and get `GiveItem`, `GMSummon` / `SpawnDino` and similar commands. ASE and ASA are listed separately; ASA-only content isn't shown for ASE. Items and creatures from the mods you subscribed to, and new content the built-in list doesn't have yet, are added by scanning the game installed on your computer (tagged Mod; they all live under the Mod category, where you can pick which mod to show; icon availability depends on the local scan). On ASA only mod content is added, with names made from the class names
- **Crafting materials (ASE / ASA)** — In Item guide (Items & creatures in older builds), wait for the local scan to finish. Search for a finished item such as Red Coloring or Basic Kibble and click its icon to see the materials, amounts and yield per craft. This includes recipes the tool can read from installed mods. Spawn quantity only affects the command. Click Scan again after updating the game or a mod.
- **Input settings**: store a server's admin password (encrypted with Windows DPAPI, readable only by your Windows user) and type `EnableCheats` with one click. Save favorite commands and record a shortcut to type one in game. Click × to disable the shortcut

Copy a generated command, or click "Type into game": Player Tools switches to ARK, opens the console, types the command and presses Enter. The console key is read from the game's `Input.ini`, falling back to the game defaults Tab (ASE) / ~ (ASA), and can be set by hand. On multiplayer servers you need to log in as admin first; in single player the commands work right away.

### ASA in-place update (experimental)

Use the public branch in a local Windows Steam library. Keep an independent copy of important saves. Exit ASA, sign in to Steam and pause the pending update before any data is downloaded or staged. Wait for both manifests to sync. Select ASA, then Game tools → Game management → In-place update → Analyze update. Check the download, game writes and space per drive. Let Steam finish updates already in progress.

Starting with v0.3.5, choose a download mode and use **Select ASA folder** to pick the game directory under the library’s steamapps/common if you have multiple libraries.

- **Steam queue** uses the paused update and both local manifests.
- **Same-account download** can plan an update before it is queued when Steam has synced the public build and both manifests. Sign in to the same account in Player Tools and the Steam desktop client. Player Tools schedules the blocks. Keep Steam signed in for authorization and transfer.
- **Steam pre-download** uses the delta markers Steam creates while preparing the update. Pause before any transfer or staging. Wait for Steam to sync missing manifests.

**Update details and activity** shows changes to the base game and installed DLC. Remaining download excludes verified cached blocks. Speed and time estimates use newly delivered blocks. Game writes can be much larger than the download. Check the space needed on each drive.

Choose Download and verify patch. Once ready, exit Steam from its menu and choose Back up and apply. The tool backs up local saves, settings and the installation record, patches the game in place and verifies changed files before updating the Steam record. Use Pause safely to stop. After an interruption, keep Steam and ASA closed, preserve the library’s `steamapps/ArkPlayerTools-ASA` folder and choose Resume update. The backups cover personal data and resuming the update. A full game rollback is unavailable. Power loss or corruption may require a fresh download.

If Player Tools cannot update ASA and writing has yet to begin, we recommend [ARK Update Assistant](https://github.com/Sylvanysc/ARK-Update-Assistant) or [ArkPatch](https://github.com/weq060601-coder/ArkPatch). After an interrupted write, resume with the original tool before switching updaters.

### ASE version switching

Quit ARK, select ASE, open **Game tools → Game version** and select the other version. Player Tools restarts Steam if it's running. The first switch caches your current version and asks Steam to download the differences. Allow space for the cache and Steam's temporary update files, which can approach the size of a full installation. If the download doesn't start, open **Beta settings** to check the selected branch.

**Save space** stores the standby version in compressed parts on the game drive or a drive you choose. Select **Compress standby version** to convert an existing copy.

The standby copy uses fast S2 compression. Each part holds about 4 GiB of source data. Larger files get their own part. **Parallel parts** defaults to **Auto**, which uses your CPU and drive type to choose how many parts to process at once. You can also select 1, 2, 4 or 8. Higher counts use more memory and temporary disk space. The tool remembers your choice.

**Fast switching** keeps both installations unpacked and requires hard links for the initial snapshot. After an interruption, connect the cache drive and select **Restore installation** to resume with the original settings.

Starting with v0.5.2, switching and recovery retry each move for up to 3 seconds if Windows temporarily locks a file or folder. If access is still denied, keep the game and cache intact. Exit ARK, Steam and apps using those folders, then check Modify permissions on the paths shown. If **Restore installation** appears, use it before switching again.

From v0.4.17, both modes preserve a junction or symbolic link at Steam’s `steamapps/common/ARK` folder. If the game is on another drive, keep it connected and allow space there for the standby copy. Choose a compression folder outside the game directory.

Once both versions are ready, you can switch locally in one click. They share saves and Workshop mods. Steam may still download new game patches.

### ASE game filters

Open **Game tools → Game filters** to enable the defaults or adjust sharpness, saturation, contrast, warmth, exposure, gamma, highlights, shadows and vibrance. Drag the divider to preview ArkColor on three scenes or your own screenshot. Screenshots stay on your PC.

**Use filters in single-player or on servers with BattlEye (BE) disabled.** Select **No BattlEye** when launching ASE in Steam. You can’t join BE-enabled servers with ReShade installed. To join one, exit ASE, remove ReShade and relaunch with BattlEye enabled. ReShade still loads when you disable effects or restore a preset. [Official compatibility list](https://github.com/crosire/reshade-shaders/blob/list/Compatibility.ini)

1. Close ASE and check your Steam or Epic folder under Game folder & setup. Click Install ReShade and all shaders. Standard ReShade comes from its official site. Effect packs share the Download mirror setting with app updates. Choose automatic selection, GitHub or a mirror. If ReShade is already present, click Install all shaders. Existing files are preserved. Keep ASE closed until setup finishes. After stopping or encountering a failed download, you can switch mirrors and click Resume installation to skip successful packs in the current session.
2. Click Enable filter and restart ASE. The first application backs up ReShade.ini. Choose Restore & remove to return to the previous preset. Under Game folder & setup, Remove ReShade removes the runtime and keeps your settings and shaders. This button appears only when dxgi.dll exactly matches the standard build offered by Player Tools.
3. Open Local ReShade effects and order, search for a shader file and expand it. Select an effect to toggle it and reorder it in the enabled list. Adjust detected parameters and edit additional saved values in their original format. Press Home in game to check options generated by macros or includes. Save, exit ASE, refresh and load the active settings before further edits. Import or export the complete local preset as an .ini.
4. [Community presets](https://arkfgf.com/en/filters) show the most downloaded presets first, with a Latest tab for new uploads. Select a preset to see the render order and settings. Open a preview in the installed app or import the downloaded .ini in the portable version. Screenshots simulate ArkColor only.
5. Player Tools checks enabled effects when you open a preset. Install all shaders to add missing files. Player Tools automatically rescans the effects. Ask the preset author about any remaining missing files and package versions.
6. Choose Share full preset to send a temporary draft to the website. Sign in with Steam and name your preset to publish your Steam name, effect selections, render order, parameters, shortcuts and simple macros. You can also rate, bookmark and delete your own presets.

In ReShade global settings, search existing ReShade.ini keys and edit values in their original format. Select Save global settings or Restore previous settings to undo the last save. The filter controls manage preset paths.

### Graphics

![Graphics settings](images/link-graphics.png)

On builds with category tabs, open **Selected** to review your choices. For ASE, use **Apply** or **Update settings** at the bottom. Open **Backup & restore** to undo changes. For ASA, copy the command at the bottom.

- **ASE**: written to `Engine\Config\BaseDeviceProfiles.ini` in the game folder and applied the next time the game starts. The original file is backed up first (`BaseDeviceProfiles.ini.arkfgf-backup` in the same folder). "Remove Player Tools changes" removes only the section Player Tools wrote; "Restore original file" puts the backup back
- **ASA**: generates console commands; press Tab in the game to open the console and paste them. Console changes expire on restart. Use Remove block to clear saved Engine.ini overrides. The "Restore global illumination" option turns global illumination back on, so Aberration caves get their color back without restarting the game
- **ASE old third-person camera**: a setting the game menu doesn't offer. The camera goes back to the old behavior and no longer zooms in and out when you turn or stand against a wall. It is written to `GameUserSettings.ini` and can only be changed while the game is closed (the game overwrites that file when it exits)
- In ASE, choose your own graphics settings. Adjust the frame rate limit under Performance and search by field name under Parameters. Review your choices under Selected. Click “Apply” the first time or “Update settings” after changes, then restart the game
- “Remove Underwater Blindness” disables scope mods and the vision effects of the Tek Helmet and Snow Owl. “Remove Water Surface” also hides placement previews, projectile trails and supply drop beams. If “Fullbright Surface Light” turns the screen half black and half white on some maps, try adding `-sm4` to Steam launch options
- **Experimental options** (ASE only): a separate group at the bottom of the list for parameters that only have scattered community reports and have not been tested in the game, currently "Water translucency", "Remove screen vignette" and "Remove island fog". Their effects and side effects are uncertain, so use them with care and restore if something looks wrong
- Gamma: type `gamma <value>` in the console in both ASE and ASA

### Clicker · Crosshair

- **Auto clicker**: toggle with a hotkey (F8 by default, choose a different key from the click target) to click the left or right mouse button or a key repeatedly, or hold it down. By default it only clicks while the ARK window is in front, and pauses and releases held keys when you switch away
- **Crosshair**: shows a crosshair at the exact center of the game window, in six styles (cross, gap cross, T, dot, circle, circle + dot) with adjustable color, size and thickness and an optional black outline. It shows even when the game isn't focused and sticks to the game window: windows that cover the game cover the crosshair too, and it follows the game window in windowed mode. Run the game in borderless or windowed mode — it isn't visible in exclusive fullscreen

Graphics tweaks, the auto clicker and the crosshair only affect your own computer. Servers have their own rules, so check that the server allows them.

### Chinese localization for ASA

Close ASA on Steam and remove other community translation patches. Keep the original game files. Go to **ASA → Game management → Translation**, choose a download route and click **Download and apply**. Launch in Simplified Chinese for bilingual item and creature names, Chinese fonts and the Troodon dossier. Some server messages may still appear in English.

Player Tools v0.4.16 supports compressed downloads for patch v1.3.0 and later. **Check and update** downloads only changed or missing parts, then unpacks and verifies them. The progress bar shows the percentage, downloaded amount, total and current speed. **Uninstall** removes the complete patch. Close the game before either operation.

### Chinese localization for ASE

Puts the built-in community Simplified Chinese translation into ASE's game files, filling in entries the official translation is missing. Set the in-game language to Simplified Chinese.

- **One-click localization**: before the first apply, Player Tools backs up the game's original Simplified Chinese file as `ShooterGame.locres.arkfgf-bak` in the same folder (`ShooterGame\Content\Localization\Game\zh` in the game folder), then replaces it with a version that has the community translation layered on top. Only matching entries are replaced, so content added by later game updates keeps the game's own translation
- **Restore**: puts the backup back. If a game update or Steam's file verification overwrites the translation, the page tells you; just apply it again. In that case Restore leaves the game's new file alone and only cleans up the leftover backup
- Restart the game for the change to take effect if it is running. After applying or restoring, the Chinese names in Items and creatures are rescanned automatically
- Localization only changes the game files on your own computer

### Painting Studio

Choose ASE or ASA and open **Game Tools → Display & controls → Painting Studio**. Choose, paste or drop an image up to 20 MB. Set the target, fit, dithering and dyes. Tile canvases up to 4×4. Preview and import directly, or export one .pnt or a ZIP of tiles (r for row, c for column). Both editions work locally and keep existing paintings. Bring dyes and left-click the matching target with your brush. Load the design at the top left. Use Open paintings folder to check ShooterGame\Saved\MyPaintings.

### ASA notes, waypoints and HUD OCR

Choose an installed map and open Notes & waypoints. Progress uses note IDs and the local profile. Unknown entries are listed separately. Track nearest uses manual or live coordinates and updates after the profile changes. Direction and straight-line distance appear on the minimap too. HUD OCR uses Windows OCR on the top-left Tek coordinates displayed with H in the foreground. Check the selected map and readings or enter coordinates manually.

Import pins, filtered notes, artifacts, loot or TXT with one name,latitude,longitude,height or SavedMinimapMarks entry per line. Skip, replace or append distinct positions. Show, hide or delete selected waypoints. Restoring the backup affects all maps.

### Graphics comparison and ASA mods

Pick individual graphics options in either game. In ASE, take the first shot and keep Graphics open while applying the settings and restarting ASE. Return to the same view for the second shot. Switch to ASE within five seconds of each capture and drag the slider to compare.

Switch back to ASA within five seconds of starting each capture. Use the same view before and after applying console commands, then compare with the slider. Apply to Engine.ini saves supported settings. Remove block clears the overrides. Keep Player Tools open until ASA exits to apply queued graphics and waypoint edits. Files are backed up before writing.

Under Game management → Mod manager, check disk usage and filter by name or ID. Back up saves and exit ASA before recycling selected folders. Empty the Recycle Bin to reclaim space. Mod structures and creatures may disappear. Subscribed mods may download again.

### Exact spawn and command queue

Expand Exact spawn in the creature admin panel to customize stats, imprint, saddle and colors. Queue commands from commands, items or creatures, reorder them separately for each game, copy a combination or set the interval and run. Use single-player or server admin privileges. Keep ARK focused during execution.

## FAQ

**I can't connect to a P2P room.** A direct connection needs both networks to allow hole punching. Most home connections work; some office, campus or strict mobile networks don't, and Player Tools tells you so instead of pretending to connect. Try another network, or ask the owner whether they have a server with a public IP.

**Where is my data stored?** Settings are in `%AppData%\ArkPlayerTools` the item and creature icons are cached in `%LocalAppData%\ArkPlayerTools\gameicons` and the scan of your game files in `%LocalAppData%\ArkPlayerTools\gamescan`. Delete these folders by hand after uninstalling if you want to remove everything.

**What goes online?** P2P rooms, the server list, comments and Steam sign-in use arkfgf.com. Missing icons are downloaded from the [ARK Wiki](https://ark.wiki.gg) the first time they are shown and cached after that; if the Wiki can't be reached, icons show a question mark and everything else still works.

**I used "ARKFGF Link" before.** From v0.1.0 the app has a new name and install folder, and the old version won't update to it. Uninstall the old version under Windows "Settings → Apps", install the new one and sign in with Steam again.

## Feedback

[Join the players’ group on KOOK](https://kook.vip/NxguR4) (group ID 90170753).

Open an [issue](https://github.com/TBro1998/ArkPlayerTools/issues) in this repository.

## Credits

Thanks to [Swintec/steam-inplace-patcher](https://github.com/Swintec/steam-inplace-patcher) for sharing the approach to chunk reuse and write ordering in large game files, and to [weq060601-coder/ArkPatch](https://github.com/weq060601-coder/ArkPatch) for sharing how to download chunks through the Steam client and resume interrupted updates. Thanks to [Sylvanysc/ARK-Update-Assistant](https://github.com/Sylvanysc/ARK-Update-Assistant) for the ideas behind download scheduling, temporary space reuse and rename handling.

- Item and creature data comes from the [ARK Wiki](https://ark.wiki.gg) ([CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)); Chinese names come from the game's official translation. Content added by scanning is read from your own game files and stays on your computer
- ARK and the in-game icons and names are owned by Studio Wildcard. ARKFGF Player Tools is a third-party tool and is not affiliated with Studio Wildcard
