# Dragon Ball: Limit Break — Online Edition 6.0

Unofficial fan-game prototype. This is the v5.0 multiplayer game with the v6.0 UI refresh and unchanged WebSocket relay. Menu artwork is embedded as compressed concept-art crops; gameplay models remain procedural. The UI uses generated concept artwork; rights to the franchise are not granted by this package. The previous HTML build is unchanged.

## Local / LAN test

1. Install Python 3.10 or newer. Extract this entire ZIP to one folder.
2. In that folder run `python -m pip install -r requirements.txt`.
3. Run `python server.py`. It listens on port 8080 by default; set the PORT environment variable to change it.
4. Open `http://localhost:8080` in a browser on the server computer. For another device on your local Wi-Fi, use `http://<server-computer-LAN-IP>:8080` and allow the port through the host firewall if necessary. Do not use localhost on the other phone.
5. Both players select Online Versus. Choose fighters. One creates a private room, then the other joins with the six-character code. Or both choose Quick Match. The host chooses the arena. The match starts automatically.
6. Keep both game windows in the foreground. Each player uses the normal touch controls or keyboard. P1 is the room host; P2 is the guest. Both must vote to rematch. Disconnects close the room.

## Internet deployment

Deploy this folder on a Python or Docker host that supports persistent WebSockets. The start command is `python server.py`. The included Dockerfile is an alternative. Expose the configured PORT, and serve the application over HTTPS with WebSocket upgrade support at `/ws`. Preserve the public Host header when using a reverse proxy. Both players must use the same deployed URL. The server serves the HTML itself, so no separate frontend hosting is required. `/health` is the health-check endpoint. A static-only host such as GitHub Pages cannot run this server. No deployment has been performed.

## Architecture and limitations

- Casual, host-authoritative combat: the room creator runs the existing 60 Hz combat simulation. The guest sends movement, held controls, and attack edges; the host returns snapshots at up to 20 Hz. A central relay manages room membership and input validation. The guest is not an AI.
- WebSocket transport with validated action names and ranges, connection heartbeat, room cap, message-size cap and basic message-rate limits. Private room codes are random. Rematches require both votes.
- Online battles use a common capsule loadout and do not award offline progression. All pre-existing offline modes remain available.
- This does not provide server-authoritative simulation, rollback, ranked play, matchmaking ratings, anti-cheat, reconnect/resume, accounts or persistence. The host can cheat and has a latency advantage; guest visuals update from received snapshots. Timing-based specials are affected by network latency. Keep the host's browser active; background throttling can stall the match. Ping is round-trip time to the relay, not to the opponent.
- Before public deployment, review IP rights, abuse controls, capacity and security. Use HTTPS/WSS, and do not use this prototype for competitive stakes.

## Verification performed

JavaScript syntax check and Python compilation. Real WebSocket protocol integration tests using two aiohttp clients passed: private room, quick matchmaking, movement/action validation, special-choice forwarding, snapshot/result relay, mutual rematch and disconnect notification. The container's browser policy blocked navigation to the local server, so browser-to-browser combat and mobile touch behavior over a live connection remain unverified. Test on two real devices before publishing.

## v6 UI checks
Browser tests with in-memory HTML at 390x844, 320x568, and 844x390 verified menu navigation, 20-fighter selection, combat startup, touch punch control, pause and online lobby navigation. Internet play was not reverified.
