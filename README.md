# INFERNO — 2D Gothic Pixel Auto-Shooter Survival Game

**CSE 107 — Make-Up Pre-Lab Assignment**  
A single-file, zero-dependency HTML5 Canvas + JavaScript "Survivors-like" survival game inspired by Dante's *Inferno* and retro gothic horror pixel art.

## How to Run
Double-click `index.html` in any modern browser — no server, build step, or external assets required.

## Controls
- **WASD / Arrow Keys:** Move The Pilgrim (weapons aim and fire automatically)
- **F** or **+**: Stress-Test — instantly spawns **+100 enemies**
- **O**: Live toggle between **`OPTIMIZED v2`** (Object Pooling + Spatial Hash Grid + Offscreen Sprite Cache) and **`NAIVE v1`** ($O(N^2)$ / $O(N \times M)$ + per-pixel `fillRect`)
- **M**: Mute / unmute procedural Web Audio gothic SFX
- **1 / 2 / 3** (or click): Choose a blessing on Level Up

## Features
- **4 Build Branches (12 Perks):** *Judgement* (Crit Chance, Crit Multiplier, Smite AoE), *Penance* (Fire Rate, Extra Projectiles, Piercing), *Wrath* (Blood is Fuel heal-on-kills, Sacred Halo orbiting blades, Base Damage), *Grace* (Move Speed, Relic Magnet, Max Vitality).
- **4 Enemy Types + 3 Dante Bosses:** *Wretch*, *Husk*, *Inquisitor Brute*, *Fallen Seraph*; plus **Charon** (00:45 — summons + Styx shockwave), **Minos** (01:30 — telegraphed dash), and **Cerberus** (02:15 — triple flame volley).
- **Circle Transitions:** *Circle I: Limbo* → *Circle V: Wrath* → *Circle VI: Heresy*.
- **Reliquary Meta-Progression:** Persistent Soul upgrades stored in `localStorage`.

## Benchmark Summary (Live Browser Measurement)
| Scenario | Engine Mode | Avg FPS (0.5s) | Frame Time | Pair Checks / Frame |
| --- | --- | ---: | ---: | ---: |
| 503 enemies | NAIVE v1 (`v1-naive`) | 97.5 – 112.8 | 2.3 ms | ~126,000 |
| 807 enemies | NAIVE v1 (`v1-naive`) | **58.9** (< 60) | 6.3 ms | ~325,000 |
| 1,002 enemies | NAIVE v1 (live `[O]`) | **31.5 – 38.6** | 9.8 ms | 501,501 |
| 502 enemies | OPTIMIZED v2 | **169.1** | 0.7 ms | 2,378 |
| 1,002 enemies | OPTIMIZED v2 | **162.4** | 1.1 ms | 10,664 |

## Git History
- `v1-naive`: Initial playable naive implementation before optimization.
- `v2-optimized`: Object Pooling, Spatial Hash Grid, Offscreen Sprite Cache, and live `[O]` toggle.
- `main`: Final audited build including re-entrancy and targeting bug fixes.
