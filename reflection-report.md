# CSE 107 — Make-Up Pre-Lab Reflection Report

**Project:** INFERNO — 2D Gothic Pixel Auto-Shooter Survival Game  
**Deliverable:** Single-file HTML5 Canvas + JavaScript (`index.html`, zero external dependencies)  
**Repository:** https://github.com/GocaYoruk1/sanctum-inferno

---

## 1. Initial Naive Performance at 500+ Enemies

I started by building a complete, playable naive build (`v1-naive`) featuring WASD/Arrow movement, automatic targeting projectiles, four enemy types (*Wretch, Husk, Inquisitor Brute, Fallen Seraph*), three Dante-inspired bosses (*Charon, Minos, Cerberus*), XP gem drops with a multi-branch upgrade system, a 0.5-second rolling Performance HUD, and a stress-test key (`F` / `+`) that spawns +100 enemies per press.

In `v1-naive`, every enemy, projectile, XP gem, and particle was allocated dynamically and removed each frame via `Array.prototype.filter()`. Enemy–enemy separation ran as an $O(N^2)$ nested loop, projectile–enemy collision ran as $O(N \times M)$, and every visible pixel-art sprite was redrawn cell-by-cell using `ctx.fillRect()`.

Live Chromium measurements on my laptop (Ryzen 9 8940HX, 240 Hz display):
- **503 enemies (`v1-naive`):** `97.5–112.8 FPS` (`2.3 ms` frame time) while newly spawned enemies were still outside the viewport and culled from rendering.
- **807 enemies (`v1-naive`):** Dropped below the 60 FPS target to **`58.9 FPS`** (`6.3 ms` frame time) as the horde entered the screen and quadratic pair checks scaled up.
- **1,002 enemies (`NAIVE v1` live toggle):** Dropped to **`31.5–38.6 FPS`** (`9.8 ms` frame time) with **`501,501` pair checks per frame**.

---

## 2. Optimization Techniques Implemented with AI Collaboration

After observing the bottleneck, I asked the AI assistant to explain and implement four complementary optimizations inside the single runnable `index.html` (plus a live `[O]` key toggle to switch between `OPTIMIZED v2` and `NAIVE v1` on the same active horde):

1. **Object Pooling & $O(1)$ Compaction:** Pre-allocated reusable pools for enemies (2,500), projectiles (800), XP gems (1,500), particles (450), floating texts, and VFX. Dead entities are recycled in-place via swap-remove instead of `Array.filter()`, and per-projectile `new Set()` hit tracking was replaced with a fixed `Int32Array(8)`.
2. **Spatial Hashing (Uniform Grid, `64×64` px cells):** Replaced both $O(N^2)$ separation and $O(N \times M)$ combat checks with a uniform spatial hash grid using bit-packed integer cell keys (zero string allocation) and `Math.floor` for negative coordinates. Large-radius bosses are inserted into every overlapped cell, and a monotonic `queryStamp` deduplicates hits without allocating temporary sets.
3. **Offscreen Pixel Sprite & Floor Pattern Caching:** Pre-rendered all 2-frame animated sprites (left/right and white hit-flash variants) once onto offscreen `<canvas>` surfaces, replacing per-pixel `fillRect` loops with a single integer-aligned `ctx.drawImage()` call, and cached each Circle's tiled cathedral floor as a repeating pattern.
4. **Late-Game XP Gem Merging (Cap at 350):** When more than 350 XP gems accumulate on the floor, newly dropped XP merges into existing large gems so long runs never flood the render pass.

---

## 3. Post-Optimization FPS & AI Bugs / Architectural Flaws I Fixed

After optimization, the game maintained well above the 60 FPS target even at double the required load:
- **502 enemies (`OPTIMIZED v2`):** **`169.1 FPS`**, `0.7 ms` frame time, **`2,378` pair checks/frame**.
- **1,002 enemies (`OPTIMIZED v2`):** **`162.4 FPS`**, `1.1 ms` frame time, **`10,664` pair checks/frame** — a **~4.2× FPS gain**, **~8.9× lower frame time**, and **97.9% fewer pair checks** compared to Naive mode on the exact same 1,002 enemies.

During live playtesting and independent code review, I caught and fixed several real AI bugs and architectural flaws:
1. **Shared Scratch-Buffer Re-Entrancy Bug:** While a piercing spear iterated over the shared `queryBuffer` from the spatial grid, a critical *Smite* AoE proc queried into the same buffer and overwrote the active list. Adding a dedicated `smiteQueryBuffer` fixed it.
2. **Square-vs-Circle Auto-Aim Bug:** The inner `320 px` grid search returned a square region, so a corner enemy at `438 px` stopped expansion and missed a closer enemy at `350 px`. I added a true circle check (`d² ≤ 320²`).
3. **Level-Up Softlock & Pooled UID Reuse:** Maxing all perks with a queued boss reward trapped the game in `LEVELUP`; draining the queue fixed it. Recycled pooled enemies now receive a fresh monotonic `uid` so airborne piercing spears never skip newly spawned foes.
4. **Playtest-Discovered Flaws:** An 11:51 live run (2,401 enemies, 129k kills) exposed an unpooled-scale XP gem flood that dragged FPS to `18.4` despite low pair checks (`28,854`)—solved by XP Gem Merging—alongside boss timer stacking (fixed by pausing the boss timer while a boss is alive), linear enemy scaling vs. multiplicative player DPS (fixed with exponential late-game scaling), missing base HP regen, unreadable initial pixel sprites, duplicate static spear rendering, and a `TR/EN` button overlapping the Performance HUD.
