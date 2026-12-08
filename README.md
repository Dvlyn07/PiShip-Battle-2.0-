# PiShip Battle

A first-person 3D naval battle game in the spirit of classic Battleship. Two to six admirals fire cannons from sea-wall towers over a vast sunset ocean, hunting hidden fleets in rival sectors.

## Features

- **Online multiplayer**: host a room, share the 5-letter code or invite link, and friends join from their own devices
- 2–6 players on one device (pass-and-play), or play against computer admirals
- Free-for-all or team mode (2v2, 3v3, 2v2v2) with twin cannons and two shots per turn
- Large, Massive and Colossal ocean sizes
- Combo points from hits, streaks, sinks and parachuted supply crates
- 12 skills: Double Shot, Scatter Shot, Line Strike, Homing Shell, Torpedo Run, Barrage, Leviathan, Radar Sweep, Sonar Ping, Star Flare, Aegis Shield, Damage Control
- Shell cam, explosions, splashes, sinking ships and synthesized sound effects

## Controls

| Action | Input |
|---|---|
| Fire | Click a tile in an enemy sector (or on the tactical map) |
| Pan over the field | W A S D (Shift = faster) |
| Change height | Q / E |
| Look around | Drag the mouse or use the arrow keys |
| Zoom | Mouse wheel, or Z for the spyglass |
| Back to cannon | H |
| Skills | 1–9, 0, -, = |
| Rotate Line Strike | R |
| Cancel skill | Esc |
| Tactical map | Tab |
| Skip shell cam | Space |
| Toggle shell cam / sound / pause | C / M / P |

## Playing online with friends

1. Open the game and type your name under **Play online with friends**.
2. One player presses **Host a room**. A lobby opens with a 5-letter room code and an invite link.
3. Friends open the same website, type the code and press **Join** (or just open the invite link and press **Join**).
4. In the lobby, everyone clicks **Sit here** on the seat they want. Seats next to each other share a team in team mode, so sit together to be allies or apart to be rivals.
5. The host picks the mode, number of admirals, ocean size and placement style, can fill seats with **Add CPU**, and presses **Start battle**. Any seat still open becomes a computer admiral.

How it works: players' browsers connect directly to each other (peer-to-peer WebRTC) using the free public PeerJS service to find each other, so no game server is needed. The host's device runs the computer admirals. If a friend disconnects, the computer takes over their fleet; if the host leaves, the room closes.

Notes:
- Everyone needs an internet connection. Online play doesn't work when you open `index.html` straight from your computer; host it on a website such as GitHub Pages first.
- Very strict networks (some school or office Wi-Fi) can block peer-to-peer connections. If joining times out, try another network or a phone hotspot.

## Put it online with GitHub Pages

1. Create a new repository on GitHub (for example `piship-battle`).
2. Click **Add file → Upload files** and drag in everything from this folder (`index.html` and `README.md`). Commit the upload.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then click **Save**.
5. After a minute or two the game will be live at `https://<your-username>.github.io/piship-battle/`.

The game is a single `index.html` file. It loads Three.js and PeerJS from the jsDelivr CDN and fonts from Google Fonts, so it needs an internet connection but no build step. You can also open `index.html` in a browser to play on one device; online rooms need the game hosted on a website.
