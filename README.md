# Skyline Courier — Ring Run over the Azure Isles

Original flight game: thread golden courier rings over a sunset
archipelago before the clock runs out. Chase view with the aircraft in
frame, lit instruments (speed, altitude, attitude, radar), compass
strip with HDG, runway and target rings ahead, islands with palms,
lighthouses, windmills, mountains and sea. Every visual is Canvas 2D,
every sound synthesised WebAudio; no network requests, no external
assets.

## Play
Open `game/index.html` in desktop Chrome, click or press Enter.
- Steer: mouse or Arrow keys / WASD
- Boost: hold Shift (teal stars refill it)
- Barrel roll: Space (brief invincibility)
- Pause / restart / mute: P / R / M

Each ring buys time (less as the route heats up; rings shrink, speed
climbs). Perfect threads pay extra, combos multiply, balloons and
sea-skimming cost hull. Ends with a delivery report and S/A/B/C/D grade.

## Build / hand in
Node 22: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
Serve locally: `node serve.ts` then http://localhost:8080
MIT licensed (see LICENSE).
