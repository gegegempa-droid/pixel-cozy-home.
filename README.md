# PIXEL COZY HOME

A playable HTML5 cozy-life-simulation starter project with Canvas rendering, account registration/login, SQLite save data, and real WebSocket multiplayer.

## Requirements
- Node.js 18 or newer
- npm
- For public multiplayer hosting: a Node.js host/VPS that supports persistent processes and WebSocket connections (HTTPS/WSS recommended).

## Run locally
1. Install Node.js.
2. Extract this ZIP.
3. Open a terminal in the project folder.
4. Install dependencies:
   ```bash
   npm install
   ```
5. Copy `.env.example` to `.env` and set a private `JWT_SECRET`.
6. Start:
   ```bash
   npm start
   ```
7. Open `http://localhost:3000`.

For testing multiplayer on one computer, open the game in two different browsers or an incognito window, register two accounts, and join the same area.

## Controls
- WASD / arrow keys: move.
- E: interact with the current area.
- On mobile: use the on-screen directional pad and the Interaksi button.
- Rumahku: travel to your private home area.
- Edit House: toggle furniture drag mode. Drag a furniture item to move it.
- Toko: buy furniture with Cozy Coins.
- Inventaris: place purchased furniture in your home.
- Save: persist progress to SQLite. Autosave runs every 30 seconds.

## Multiplayer
The server uses WebSocket at `/multiplayer`. Authenticated players join a room named after the current area. Each room is limited to 20 concurrent connections. Position updates, join/leave events, emotes, and chat are sent through the server. This is real network multiplayer, not bots.

To play together over the internet, deploy this Node app to a public Node.js host and share its HTTPS URL. The host must allow WebSocket upgrades. Do not deploy with the default JWT secret.

## Database
SQLite is created automatically at `data/cozy-home.sqlite`. Tables:
- `users`: account ID, username, password hash.
- `saves`: serialized game progress and house layout.

Back up the `data` folder regularly. For a larger production game, migrate to PostgreSQL and add database backups, moderation tooling, rate limits, and server-side validation for all game actions.

## Deploy online (general steps)
1. Choose a Node.js VPS/host that supports WebSockets and persistent storage.
2. Upload/extract this project.
3. Set environment variables:
   - `PORT` (provided by host if applicable)
   - `JWT_SECRET` (long random secret)
   - `DB_PATH` (persistent disk path, e.g. `./data/cozy-home.sqlite`)
4. Run `npm install` and `npm start` (or configure the host's Node start command).
5. Enable HTTPS. The client automatically uses `wss://` when served over HTTPS.
6. Open the public URL on your phone or computer.

Do not use static-only hosting such as a plain GitHub Pages site for the complete multiplayer version: it cannot run this Node/WebSocket server. Static hosting can serve the frontend, but the API and WebSocket server must be hosted separately and configured to use the backend URL.

## Current playable scope and next development milestones
This is a functional first playable build, not the complete feature list from the design brief. Included now: registration/login, persistent save, 2D Canvas world, six areas, keyboard/touch movement, basic player avatars, real-time multiplayer movement and chat, room capacity limit, emotes, Cozy Coins/EXP rewards, furniture shop, inventory placement, and draggable house furniture.

Next milestones for a full commercial-scale version:
- Private invite codes and owner-controlled house visits.
- Friend requests, friend list, block/report and moderation dashboard.
- Server-authoritative inventory/economy and anti-cheat validation.
- Full sprite sheets and frame-based character animation.
- Real fishing, cooking, farming growth cycles, pets and daily quest rotation.
- Room interiors with proper tile-based collision and multi-room house layout.
- Sound/music assets, accessibility settings, localization and performance profiling.
- Production database migration, backups, rate limiting and account recovery.

## Important safety/security notes
This is a learning/early-access codebase. Before opening it to the public, add rate limiting to authentication and chat, moderation/report workflows, secure secret management, HTTPS, automated backups, and server-side validation of all economy and placement changes. Never commit `.env` or your database file to a public repository.
