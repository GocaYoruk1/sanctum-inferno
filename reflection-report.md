# CSE 107 Make-Up Pre-Lab — Short Reflection Report

**Project:** INFERNO (2D Gothic Pixel Auto-Shooter Survival Game)  
**Build:** Single-file HTML5 Canvas + Vanilla JavaScript (`index.html`, zero external dependencies)

---

## 1. Initial Naive Performance at 500+ Enemies

I started by building a complete, playable naive version (`v1-naive`) with four enemy types, three Dante-inspired bosses (*Charon*, *Minos*, *Cerberus*), a 12-perk level-up system, an on-screen 0.5-second rolling FPS HUD, and a stress-test key (`F` / `+`) that spawns +100 enemies per press.

In the naive build, every enemy, projectile, XP gem, and particle was allocated dynamically and cleaned up each frame with `Array.prototype.filter()`. Enemy–enemy separation ran as an $O(N^2)$ nested loop, projectile–enemy collision ran as $O(N \times M)$, and every visible pixel-art sprite was redrawn cell-by-cell with `ctx.fillRect()` each frame.

On my test machine (Ryzen 9 8940HX, 240 Hz display in Chromium), initial measurements were:
- **503 enemies (`v1-naive`):** `97.5–112.8 FPS` (`2.3 ms` frame time) while newly spawned enemies were still off-screen and culled from rendering.
- **807 enemies (`v1-naive`):** FPS dropped below the 60 FPS target to **`58.9 FPS`** (`6.3 ms` frame time) as the horde entered the viewport and quadratic pair checks scaled up.
- **1,002 enemies (`NAIVE v1` mode):** FPS fell sharply to **`31.5–38.6 FPS`** (`9.8 ms` frame time) with **`501,501` pair checks per frame**.

---

## 2. Optimization Techniques Implemented with AI Collaboration

After confirming the bottlenecks, I asked the AI assistant to explain and implement three complementary optimizations while keeping the entire game in a single runnable `index.html` file (plus a live `[O]` key toggle to compare Naive vs. Optimized on the same active horde):

1. **Object Pooling & Zero-Allocation Compaction:** Pre-allocated reusable pools for enemies (2,500), projectiles (800), XP gems (1,500), particles (400), floating damage texts, and telegraphs. Dead entities are removed in $O(1)$ via in-place swap-remove instead of `Array.filter()`, and per-projectile `new Set()` hit tracking was replaced by a fixed-size `Int32Array(8)`.
2. **Spatial Hashing (Uniform Grid, `64×64` px cells):** Replaced both $O(N^2)$ enemy separation and $O(N \times M)$ projectile/aura collision checks with a uniform spatial hash grid using bit-packed integer cell keys (avoiding string allocation) and `Math.floor` for negative coordinates. Large-radius bosses are inserted into every cell overlapped by their bounding box, and a monotonically increasing `queryStamp` deduplicates multi-cell hits without allocating temporary sets.
3. **Offscreen Pixel Sprite & Floor Pattern Caching:** Pre-rendered every pixel-art sprite (normal and white hit-flash variants) once onto offscreen `<canvas>` elements at integer pixel scales, replacing hundreds of `fillRect` calls per enemy with a single integer-aligned `ctx.drawImage()` call, and cached each Dante Circle's cathedral floor as a repeating pattern.

---

## 3. Post-Optimization FPS & AI Bugs / Architectural Flaws I Fixed

After optimization, performance exceeded the 60 FPS target by a wide margin even at double the required enemy count:
- **502 enemies (`OPTIMIZED v2`):** **`169.1 FPS`**, `0.7 ms` frame time, **`2,378` pair checks/frame**.
- **1,002 enemies (`OPTIMIZED v2`):** **`162.4 FPS`**, `1.1 ms` frame time, **`10,664` pair checks/frame** — a **~4.2× FPS increase**, **~8.9× lower frame time**, and **97.9% fewer pair checks** compared to Naive mode on the exact same 1,002 enemies.

During testing and independent code review, I found and fixed several concrete bugs and architectural flaws introduced by the AI:
1. **Level-Up Softlock:** When all perks were maxed out and a boss reward queued another level-up, `openLevelUp()` returned early after hiding the modal, trapping the game in the paused `LEVELUP` state. I fixed it to drain the queue and resume `PLAYING`.
2. **Shared Scratch-Buffer Re-Entrancy Bug (v2):** While a piercing projectile iterated over the shared `queryBuffer` returned by the spatial grid, a critical *Smite* AoE proc ran another spatial query into the same `queryBuffer`, overwriting the active iteration list. Splitting AoE queries into a dedicated `smiteQueryBuffer` resolved this.
3. **Square-vs-Circle Auto-Aim Bug (v2):** The expanding spatial search stopped whenever the inner `320 px` square cell query returned any enemy—so a corner enemy at `438 px` prevented finding a closer enemy at `350 px`. I fixed it to stop early only when a target lies within the true `320 px` circle (`d² ≤ 320²`).
4. **Pooled Enemy UID Reuse, Dead-Boss HUD, & Input Edge Cases:** Recycled enemies now receive a fresh monotonic `uid` so airborne piercing spears cannot skip newly spawned enemies; the boss health bar now selects a live boss *after* combat resolution; and `e.repeat` / window `blur` guards prevent accidental multi-hundred spawns when holding `F` or stuck movement keys.
