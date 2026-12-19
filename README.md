[README.md](https://github.com/user-attachments/files/36585212/README.md)
# 🛸 XENO-MERGE // 1024

![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Web Audio API](https://img.shields.io/badge/Audio-Web_Audio_API-9D00FF?style=for-the-badge)
![License](https://img.shields.io/badge/Author-Amen144-39FF14?style=for-the-badge)

> **[RU]** Автономная браузерная 2D-аркада в стиле **Alien vs. Predator** с круглой ареной, физикой упругих столкновений, процедурным синтезатором звука и психоделической сакральной геометрией. Концептуальное продолжение портативной консоли **RADIAL CONSOLE**.  
> **[EN]** Standalone browser 2D arcade game inspired by **Alien vs. Predator**, featuring a circular arena, elastic collision physics, procedural Web Audio synthesis, and psychedelic sacred geometry. A conceptual spin-off from the **RADIAL CONSOLE** project.

### 🎮 About the Game
**XENO-MERGE** blends "2048" merging mechanics with chaotic cosmic pinball inside a circular arena. Players launch bio-spheres from the bottom gate; colliding spheres of equal value merge, double their number (`1 → 2 → 4 → 8 → ... → 1024+`), and shift through a vibrant neon palette. Reaching the target limit triggers an **Acid Explosion** shockwave that clears space and awards massive bonus points.

### ✨ Key Features
* **Zero-Dependency Single File:** Everything (HTML5 Canvas rendering, physics engine, and audio synthesizer) lives inside a single `.html` file—no external assets or libraries required.
* **Procedural Audio Engine (Web Audio API):**
  * Plasma pulse upon launching a sphere.
  * Harmonic bell chimes on wall rebounds (pitch scales dynamically with sphere tier and impact velocity).
  * Bubble-pop synthesis on merges and deep sub-bass detonations on limit explosions.
* **Special Spheres & Arena Modifiers:**
  * **★ Joker (Chameleon):** Merges with any standard sphere, instantly doubling its value.
  * **☢ Plasma Bomb:** Detonates on contact, vaporizing up to 3 lowest-tier spheres to relieve arena congestion.
  * **Gravity Vortex:** Toggleable spiral pull toward the central Predator mandala.
  * **Auto-Spawn:** Hands-free turbo launcher mode.
* **Live & Code Customization:** Adjust the merge limit (`16` – `8192` or custom input) directly from the top HUD bar, or tweak core physics constants (`ARENA_RADIUS`, `BASE_RADIUS`, `SPEED_MULTIPLIER`) at the top of the `<script>` block.

### 🕹 Controls & HUD
* **`Spacebar` or `Left Mouse Click`** inside the arena — launch a `(1)` sphere from the bottom gate.
* **Top HUD Bar:**
  * Real-time counters for active spheres, highest tier reached, score, and rapid-merge combo multiplier (`x2`, `x3`... within 1.5s intervals).
  * Color-coded breakdown chips for every active sphere tier.
  * Quick toggles for **AUTO**, **GRAVITY**, **SOUND**, and **RESET**.

### 🚀 Quick Start
1. Download `xeno_merge_1024.html` from this repository.
2. Open it directly in any modern web browser (designed for `1280×1024` viewport or larger).

---

## 👤 Author & Related Projects
* **Author:** [Amen144](https://github.com/Amen144)
* **Hardware / Retro Concept:** **RADIAL CONSOLE** — Portable gaming & mathematical retro-console with a round display (`ESP32 / GC9A01A` port; modes: *Cyclo Pong, Reactor, Fractals*).
