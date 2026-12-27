# WARLORD Fleet Command

**Star Citizen fleet coordination for Windows and Linux** · 0.36.0 · Desktop test build

**[Download for Windows x64 (41.5 MB)](https://github.com/AlikEscobar/WARLORD-Fleet-Command/releases/download/v0.36.0/WARLORD-0.36.0-Win64.zip)** · [Release notes](https://github.com/AlikEscobar/WARLORD-Fleet-Command/releases/tag/v0.36.0) · [Source archive](WARLORD-0.36.0-Source.zip) · [SHA-256](SHA256SUMS.txt)

Close older builds and back up `%LOCALAPPDATA%\WARLORD-Test-033` if it exists. Extract the entire Windows ZIP into a new folder, then open `WARLORD.exe`. This beta is unsigned. Check for **v0.36.0** on the start page. The launcher's title bar still reads 0.35.0.

Plan a crew, give timed orders and follow acknowledgments from your HUD. WARLORD connects a private fleet of up to 50 players directly. There is no WARLORD account or central server. One player must provide a reachable network address. Start with two trusted players in training mode.

### Solo and fleet test

Start with the included German quick guide. Choose Solo for Escobarium 1.5 RC1, the itinerary, and the optional mining views. Choose Create fleet or Join fleet for multiplayer. The built-in calculator estimates mining yield and lets you add the result to your itinerary. This version reuses WARLORD-Test-033. Back it up first. If absent, the app imports supported local data from 0.32. It leaves the old profile, HUD access link and credentials alone. Choose Solo → Ores to use the mining calculator. The guide supports correction, reset, visit tracking and JSON import/export. The distributed binary targets Windows x64.

### Escobarium globe

Solo opens in **3D** by default. Drag to rotate and scroll to zoom. Select the globe icon to bring the whole planet back into view. Choose **2D** to return to the flat map. Both views use your existing locations, calibration and flight history. The flight tracks layer also links adjacent unfinished itinerary stops on the same globe with a dashed cyan line. With a valid fix, the globe shows the route toward your selected destination along the surface. The line gives a bearing reference. Check your altitude and terrain in the game.

The globe uses 26 local relief maps. ArcCorp, Crusader and Pyro V use illustrative surfaces. The lighting is for legibility and does not predict daylight at a landing site. The bundled Windows launcher still shows 0.35.0 in its title bar. Verify **v0.36.0** on the start page.

### Guided flight and command views

Choose a destination in the Solo guide. The logbook and HUD share a temporary task with the destination world and a suggested quantum marker where available. With a live telemetry connection the guidance follows alignment, travel, interrupted jumps and confirmed arrivals. Near the surface, type `/showlocation` in the game chat when prompted. A fresh matching fix with a calibrated target replaces the temporary task with bearing and distance. Your own tasks stay in the logbook. If the route is unconfirmed, check the selected marker and current world. Keep Solo open for travel announcements.

Team Command groups your orders, roster and quick actions in one view. Open the compact ship image to enlarge it. Member keeps the current assignment and report controls together. On small screens or with a long roster, scroll inside the relevant panel.

### Running the desktop package

| Platform | Start after extracting the complete package | HUD |
|---|---|---|
| Windows 10/11 x64 | Double-click **WARLORD.exe**. Keep the loader DLL and app folder beside it. Requires Microsoft Edge WebView2 Runtime. Python is bundled. | External overlay and in-app view |
| Linux x86-64 (source build) | See [BUILD.md](BUILD.md) for native dependencies and build instructions. | In-app view |

Close older WARLORD and Escobarium builds and their background workers before starting this update. This is a desktop test package.

[Deutsch](START-DE.txt) · [Русский](START-RU.txt) · [Test record](TESTING.md) · [Security and privacy](SECURITY.md) · [Third-party notices](THIRD_PARTY.md)

**Before you install** · This is an independent, free, noncommercial fan project. It is not affiliated with, endorsed or supported by RSI or Cloud Imperium Games. Review the [developer terms](RSI-LICENSE.txt) and [operating limits](SECURITY.md). Before using or redistributing the Windows build, review the [Microsoft Distributable Code conditions](THIRD_PARTY.md#windows-runtime). All players should use this build and fresh WL26 invitations.

### Appearance and sound

Select **05 Hybrid** for the dark palette or **06 Polar** for the light palette. The same choice applies across Solo, Mining and Fleet. Open the speaker menu and choose Victoria (English, default), Lena (German) or Светлана (Russian). The three voices work offline. The choice is saved independently of the interface language. Adjust voice, click and hover levels separately. Turn Navigation off to mute travel announcements while keeping the route visible.

The 319 ship and ground vehicle entries include local images from RSI. A reference label identifies the 57 entries that show a related model. Personal photos take precedence on this device. The model button opens the RSI page in a browser. This build is for private review pending permission to redistribute the images.

Both modes use Panorama for monitor selection, drag positioning, X/Y coordinates, scale and opacity. Solo retains Vector, Orbit and Compact and saves its own layout.

### Desktop behavior

WARLORD uses Rust and Tauri to own the main window, launch a local Python worker over private pipes and stop it on exit. The web interface is embedded in the application. Windows may show background WebView and Python processes. Minimizing keeps the fleet running. Reopening the app brings the existing window forward. The optional Windows overlay runs independently of the main view.

The last hosted operation title, mode, port and uncrewed formation are saved locally. Choose **Reuse plan** to prefill a new operation. Check your current network address before creating the fleet. Invite each player again. The session, player list, permissions, orders and invitation codes are never reactivated by this action. Guests need a new invitation.

## From a plan to a live operation

- **Fleet command** · Pick a flagship, add escorts beyond the old six-ship limit, attach flight or ground teams and assign players to seats. Save an empty formation for the next operation.
- **Team command** · Give a team or one player an order with an optional deadline. Follow acknowledgments, contact reports and availability.
- **Member** · Check your assignment, report a problem and follow fleet, team and personal objectives. Built-in messages use each player's language.
- **My space** · Set up your local Star Citizen connection and adjust your HUD. Your passphrase and telemetry stay on your device. Each crew status report is entered manually. Check your public handle before joining. Everyone in the operation can read its orders.

Personal reports appear for your own crew or ground group. For contact on foot, select a compass or clock direction and range. Twelve o’clock follows the group’s advance. For ship contacts select a direction relative to the bow. The last choice sends immediately. Relays can see traffic they forward. Keep sensitive data out of reports.

## Language selection

The launch page uses a supported system language when possible. Solo, mining and fleet support the same ten interface languages. Select the flag on the start screen or on any of the four operation tabs. Choose English, German, Russian, French, Spanish, Simplified Chinese, Japanese, Italian, Brazilian Portuguese or Dutch. The list scrolls on short screens and supports arrow keys, Enter and Escape. WARLORD remembers the choice in the local profile. Players in one fleet can use different languages.

The planner, telemetry interface, team and member views and Panorama HUD use local dictionaries. Built-in commands and reports are displayed in each recipient’s selected language. Callsigns, ship model names, user-defined group names, custom text and instructions typed by players are preserved. No translation service is required. Appropriate system fonts are needed to display Chinese or Japanese. The Windows overlay requests Microsoft YaHei UI or Yu Gothic UI for those scripts.

## Telemetry

In live mode, enter or paste your public Star Citizen handle once. WARLORD checks it against the current game sample on your computer. The name you enter is visible to the fleet. WARLORD saves your entry on this device after creation or admission. Subsequent sessions skip the name field only on an exact match. Use **Forget saved name** on the fleet entry screen to erase the local copy. If the game has no character name in its main menu, enter the game world. Training assigns a temporary name. The Windows build can save a verified passphrase with Windows Credential Manager if you choose. Linux keeps it in memory only. Do not send your passphrase to anybody.

### Crew vitals

Team Command and the HUD display your own live readings and status messages from your crew. In training, **Start simulation** enables synthetic samples visible to the fleet until you stop or the samples expire. Unit numbers in AURA alerts are local to the current session on your computer. An explicit casualty report triggers KIA. Missing or zero telemetry cannot establish death.

## Before you start

The first contact needs a numeric IP address that your teammates can reach. No vendor server, account, public directory, external address lookup or automatic router configuration. On a LAN use the contact's LAN IP. Across the internet the contact needs a reachable public IPv4 address with TCP forwarding to that PC or a globally reachable IPv6 address and a matching firewall rule. The default fleet port is TCP 47839. The local browser and game ports must remain private. All members can read fleet messages, including addressed orders. Only exchange invitations privately. See [SECURITY.md](SECURITY.md) for what is shared and how to stop sharing.

## First flight

1. Launch the matching desktop package as described above. Select a language using the flag. The local check only confirms that WARLORD can bind the address and port on this PC. If your friend cannot connect, read the specific join status before changing network settings.
2. For a first connectivity test, everyone should select **Training without game telemetry**. Live mode requires local Game Telemetry. In Star Citizen choose Options → Comms, FOIP, VR & Head Tracking. Set **Local Services Access** to **Local Only** and **Game Telemetry** to **Yes**. Paste the current Game Telemetry Passphrase into WARLORD on your own PC and click Connect or press Enter. Wait for live telemetry and enter your handle if prompted. If needed, use Diagnostics → Copy status. Never send anyone your passphrase. See the [RSI telemetry guide](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/telemetry/). Use the same mode for the entire fleet.
3. One person selects **Create fleet**, supplies an operation name and a reachable address with port. Suggested addresses are local interface candidates, not an external connectivity test. Choose **Invite → Copy** and privately send the complete WL26 invitation. Generate a different one for each player. They expire after 15 minutes.
4. Other players select **Join fleet**, paste the invitation, and wait. Compare the 12-character ID over a trusted voice channel. FleetCom approves each request. The first five admissions including the founder determine the voting group. Choose them carefully.
5. Creating the fleet opens the planner for FleetCom. Set a flagship from the ship catalog, load a template or drag a hull from the resource pool. Each escort is a ship with its own crew. Attach teams via the plus sign on the ship, drag their handles to reorder them and assign vehicles. Saved fleet templates contain groups, ships, vehicles and vacancies. A previous WARLORD template can be imported as JSON. Names added directly to the planning canvas are placeholders. They do not grant command rights or receive messages.
6. Approve the application in the lower part of the player pool after checking the ID. Drag the new player from the upper pool onto your flagship and select Engineer. Set a fleet objective above the tree and a group objective on the flagship. In Team command, send the engineer a 30-second personal order. The other player can acknowledge it under Member and report AFK for ten minutes and low ammo. Use P2P in the navigation bar to manage contacts and choose a successor.
7. HUD → Live shows the current operation. Demo uses sample data. Windows supports a separate overlay. Linux uses the live in-app view. Select a monitor, move the HUD, and adjust size and opacity. Full-screen games may obscure the external Windows overlay. Use My space to adjust the game connection, then close the WARLORD desktop window when finished.
8. The service record covers the current operation. Portraits and settings are local. Long-term careers, awards, cross-session accounts and cloud storage are outside this build.

## Redundancy

The founder is the first contact and initial FleetCom. Up to two trusted players can volunteer their own reachable addresses. A second usable path is needed for failover when the first contact goes down. Check the actual contact count on each PC. With fewer than five members the founder must stay online. At five members, three of the fixed five automatically sign each new snapshot. Five people can exercise the whole flow since contact and voting roles can overlap.

If FleetCom loses connectivity for 30 seconds, the designated deputy may request command. If the deputy is also absent, agree on one eligible member before clicking. A quorum must confirm the new state. The original process can request command back when reconnected. A restarted process has a new identity. A successful handover puts the newly elected leader on the bridge and the previous leader in reserve. Recheck crew assignments after command returns. A split vote or an interrupted write can pause the operation. Start a new room if it cannot recover. See [TESTING.md](TESTING.md).

## Source checkout

Extract `WARLORD-0.36.0-Source.zip` first. The source archive contains both platform launchers for development. It excludes portable binaries, Python and wheels. See [BUILD.md](BUILD.md) for the Tauri build. To run just the worker with its development browser interface, use `python main.py` from the source directory. Use CPython 3.10–3.14 with TLS 1.3 and OpenSSL 3 or 1.1.1. For game telemetry install [requirements.txt](requirements.txt) into a private virtual environment.

## Repository contents

- `main.py` serves only the local UI. `index.html`, `ui.js`, `style.css`, `languages.js` and `languages.css` provide the fleet entry screen and shared language menu.
- `fleet.html`, `planner.js`, `bridge.js` and `boards.js` implement the ten-language operation interface. The test catalog includes offline RSI photos for 272 ship models and 47 ground vehicles. Model data are a snapshot. Check the in-game loadout before flight.
- `profile_store.py` persists the personal portrait, language, symbol preference and fleet templates. `structure.py` validates the command hierarchy.
- `fleet.py` manages roles, state transitions and confirmations. `network.py` and `peer_identity.py` handle transport and session keys.
- `instruments.py` reads local game data. `overlay.py`, `panorama.py` and `windoworder.py` handle the Windows HUD. The embedded preview in `hud.js` draws the same instructions.
- `selftest.py` and `test/` exercise the distributed behavior and local instruments.

For catalog background, see the [RSI Ship Matrix](https://robertsspaceindustries.com/en/ship-matrix), [Star Citizen Wiki](https://starcitizen.tools/) and [ship data snapshot](https://github.com/StarCitizenWiki/scunpacked-data/blob/997c6a2e221c432ab8dfd43cbbca640b4e2e8494/ships.json).

## Feedback and rights

Use [GitHub Issues](https://github.com/AlikEscobar/WARLORD-Fleet-Command/issues) for reproducible problems or suggestions. Include the build, operating system, language, steps and expected result. Never post credentials, invitation codes, private URLs, network addresses or player details. For private matters follow [the reporting instructions](SECURITY.md#report-a-problem).

The generated telemetry bindings are covered by [RSI-LICENSE.txt](RSI-LICENSE.txt). The adapter, operation interface, session protocol, overlay and launchers are WARLORD integrations. Each bundled dependency retains its own [terms](THIRD_PARTY.md). Publishing the source for inspection does not grant a separate open-source license for WARLORD.
