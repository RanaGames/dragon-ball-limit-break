# Dragon Ball: Limit Break — v10.0
Unofficial fan prototype, for personal testing. No official game assets or server affiliation. The included procedural fighters are not professional rigged character models.

## Run offline
Open `index.html` in a modern browser. All game assets are embedded. Use mobile touch controls or the keyboard; the Move List explains the controls. No server is required for offline modes. Local save keys from previous builds are retained (browser/origin permitting).

## Run multiplayer
Python 3.10+ is required.

```sh
python -m pip install -r requirements.txt
python server.py
```
Open `http://localhost:8080` on the host computer. For other devices on the same network, use the host computer's LAN IP with port 8080 and allow the port in the firewall. For internet play, deploy the entire folder to a Python-capable web host, enable HTTPS and WebSocket upgrades, preserve the public Host header, and open the same hosted URL on both devices. The included Dockerfile is an alternative. The client connects to `/ws` on the same origin. `GET /health` is available for health checks. Nothing is pre-hosted.

Select Online Versus, choose a fighter, create/share a private room or Quick Match. Both players should keep the game in the foreground. Rematch requires both players to vote. A disconnect closes the room. Online uses standard capsules. The v10 server and v10 client must be deployed together: the new protocol requires match IDs and sequence numbers.

## v10 additions
- Eased procedural punches, alternating strikes, kick poses, movement and defensive/recoil stances. Additional costume and face details.
- Four cinematic presentation families: beam, orb, barrage and strike. Existing combat timing and damage are unchanged. Transformation name overlays; no forced gameplay pauses.
- Combat Academy: five repeatable skill drills with locally saved completion.
- Fighter Profile: locally recorded completed matches, wins and per-fighter offline win counts. Online totals are informal, not authenticated rankings. No rewards for academy drills and no new purchases.
- Reduced aura/effect option and camera shake toggle.
- Guest position interpolation, release controls on blur, match/sequence checks and basic snapshot bounds validation.

## Tests
`python test_server.py` exercises private rooms, quick matching, input sanitization, old/duplicate packet rejection, snapshot validation, special-choice relay, results, rematch and disconnect. Browser smoke tests used an embedded HTML document in Chromium at mobile sizes and covered menus, academy transformation completion, effect settings, all 20 fighter renders, cinematic families, melee damage, real snapshot schema compatibility, and record deduplication. Local file navigation and a full two-browser network match could not be tested in the restricted browser environment. Physical-device performance is not verified.

## Limitations
Host-simulated casual matches, not server-authoritative combat. Schema validation does not establish that host decisions are honest. No accounts, public ranked ladder, dedicated simulation, rollback netcode, online tournaments or professional 3D asset pipeline. Profiles are device-local. For production, add authenticated accounts, server-side deterministic combat, rate/connection hardening, comprehensive end-to-end tests and appropriate IP permissions before distribution.
