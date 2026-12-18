# VICE COAST — 3D Online City Prototype

A browser-based, original open-world city prototype made with HTML, CSS, JavaScript and Three.js. It is inspired by modern open-world crime games, but uses original code and procedurally generated environments.

## Run locally
The game uses JavaScript modules and CDN libraries, so run it from a local web server (not by double-clicking `index.html`).

For example, if Python is installed:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html`, `style.css`, `game.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Open the published Pages URL.

## Online multiplayer
- One player enters a room code and clicks **HOST**.
- Friends enter the exact same code and click **JOIN**.
- The host shares the room code with friends.
- Multiplayer uses PeerJS and its public signaling service; player position updates are peer-to-peer relayed through the host.
- Both players need internet access. The host must keep the game tab open.
- Public signaling is a convenience for this prototype, not a dedicated production server. It may be rate-limited or unavailable; don't use private information as a room code.

## Controls
- WASD: walk / drive
- Shift: sprint
- E: enter/exit nearby car or interior
- F: side hustle reward
- Mouse: camera look (click the game first)
- Space: jump (prototype placeholder)
- M: not currently assigned

## Current prototype features
- Procedurally generated 3D coastal city blocks, roads, buildings, palm trees and water
- Third-person character movement and camera
- Drivable cars
- Walk-in building interiors
- Wandering NPC pedestrians
- Cash counter and basic interaction prompt
- PeerJS room hosting/joining with remote player avatars

## Notes / next steps
This is an early playable foundation, not a full commercial-scale game. The browser build uses Three.js and PeerJS as ES modules. It does not include Rockstar assets, GTA story content, voice chat, persistent accounts, anti-cheat, dedicated servers, advanced vehicle physics, or a complete mission system. The city is generated locally in each browser, so the same room code is best used with the same build/version.
