# GORA Hunt

A VR horror game for the Meta Quest browser: Gorilla Tag-style movement, one monster, a lot of monkes.

**Play:** open the GitHub Pages link in the Quest browser, pick a room code (or open a friend's invite link), then Enter VR.

- Up to 4 players per room code, plus bots. No accounts needed.
- Voice chat: allow the microphone. Click the left stick (or press M on desktop) to mute.
- Players connect directly to each other. Free public servers only introduce them.

- `light.wasm` holds the baked lightmaps (shadows, corner shading and bounced light) for every map. Upload it with `index.html`. Without it the game still runs, but surfaces fall back to plain real-time lighting. `bake.wasm` from older versions is no longer used.
- `ghost.wasm` is the ghost model for the Ghosts event (code 666). It loads only when 666 is typed. Without it a plain stick figure stands in.
- `mechanic.wasm` is the Mechanic monster (7,000 Sapphires) and `mstep.mp3` its footstep. Without them the Mechanic just isn't in the shop or the line-up.
