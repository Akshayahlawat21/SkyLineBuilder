# Skyline Builder — 3D Cyberpunk Stacking Game

A high-performance, physics-based 3D browser game where players drop anti-gravity blocks from a swinging crane to build the tallest, most stable tower. Built with Three.js, HTML5 Canvas, and Vanilla JavaScript.

![Skyline Builder Gameplay](https://github.com/Akshayahlawat21/SkyLineBuilder/assets/placeholder_image.png)

## 🎮 Play the Game
To play, just open the `index.html` file in any modern web browser or serve it using any local static file server.

## ✨ Features
* **Three.js 3D Rendering**: Beautiful custom-developed lighting, shadows, and low-poly 3D aesthetics. The background dynamically progresses from sunset to deeply starry night as your tower gets taller.
* **Physics Engine**: True gravity acceleration, intersection calculations (AABB bounding blocks), momentum, and camera shake all handled organically.
* **Synthesized Audio Engine**: All sound effects (sub-bass crane hum, musical landing chimes, impact noises) are generated entirely through the Web Audio API. Zero external audio assets are used!
* **Progressive Difficulty**: The swinging crane speeds up and the pendulum sway increases progressively as your block count rises.
* **Combo & Score System**: Calculates stacking overlaps allowing for `Perfect` (+200, combo reset) vs `Great` (+75) vs `Good` placements.
* **Local Leaderboards**: Your highest towering accomplishments are securely cached locally.
* **Mobile Ready**: Built to adapt flawlessly to touch screens (`touchstart`). It calculates matrix ratios securely regardless of vertical (phone) or horizontal (desktop) monitors. 

## 🛠️ Built With...
* Single module **ES JavaScript**
* **ThreeJS** (`0.160.0`) imported raw via CDN.
* Cyberpunk Neon styling via Glassmorphism using raw layout `CSS`.

## ⚙️ Architecture & Mechanics
1. **Renderer**: Manages camera targets, calculates the ambient lights, skyboxes.
2. **PhysicsEngine**: Computes continuous delta-time logic (`vy += GRAVITY * dt;`). Manages overlap ratios and overhang debris fragmentation.
3. **AudioEngine**: Utilizes raw sine/sawtooth buffers piped through biquad frequency cut-offs for generating on-the-fly sound textures.

## 👷‍♂️ How to Play
1. **Start**: Press `Start Building`.
2. **Drop**: Click / Tap the screen anywhere to drop the current block.
3. **Stack**: Do not misalign! The block will perfectly trim itself if misaligned, causing the NEXT block to be smaller!
4. **Survive**: Build the tallest possible tower without letting the center of mass collapse.

## License
MIT
