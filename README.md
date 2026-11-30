# BlockCraft

A tiny browser voxel sandbox game in a single HTML file: procedural terrain
(hills, beaches, snow peaks, trees, water), day/night cycle, block
breaking/placing, walking/swimming/flight, and a 10-block hotbar.
Textures are generated procedurally at load — no assets, no network calls.

## Play

Open `index.html` — or play the hosted demo on GitHub Pages (see repo
description/link).

## Controls

- WASD move, Space jump, Shift sneak
- Mouse look, Left click break, Right click place
- 1–0 select block, F toggle flight, T fast-forward time, Esc release mouse

## Tech

- Three.js r160 (vendored `three.min.js`, official build, sha256-verified)
- Chunked voxel world (32×64×32 chunks) with face-culled merged meshes
- Seeded value-noise terrain, DDA block raycasting, AABB physics
