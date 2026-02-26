# VOXEL ENGINE PLAN FOR MOBILE GAMES

## Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [Chunk Management](#2-chunk-management)
3. [Rendering Pipeline](#3-rendering-pipeline)
4. [Mobile-Specific Optimizations](#4-mobile-specific-optimizations)
5. [Physics and Collision](#5-physics-and-collision)
6. [World Generation](#6-world-generation)
7. [File/Save System](#7-filesave-system)
8. [Technology Stack Recommendations](#8-technology-stack-recommendations)
9. [Implementation Sequencing](#implementation-sequencing-milestone-plan)
10. [Risk Register](#risk-register)

---

## 1. Architecture Overview

### Core Design Philosophy

The engine uses a **data-oriented, component-first** architecture. All hot-path data is stored in flat arrays (Struct-of-Arrays) rather than object hierarchies to maximize cache efficiency on ARM CPUs found in mobile devices.

### System Dependency Graph

```
WorldGen ──> ChunkManager ──> MeshBuilder ──> Renderer
                │                               │
                ├──> PhysicsWorld <─────────────┘
                │
                └──> SaveSystem
```

### Core Systems

| System | Responsibility | Update Frequency |
|---|---|---|
| ChunkManager | Load/unload/stream chunks | Every frame |
| MeshBuilder | Greedy mesh generation | On chunk dirty flag |
| Renderer | Draw calls, culling, LOD | Every frame |
| PhysicsWorld | AABB collision, raycasts | Fixed 20ms tick |
| WorldGen | Procedural noise-based generation | Background thread |
| SaveSystem | Serialise/deserialise regions | On demand |

### Data Structures

**Block ID encoding (16 bits)**

```
Bit 15:    Reserved (always 0)
Bits 14-8: Block type (128 types max in v1)
Bits 7-4:  Metadata nibble (orientation, variant)
Bits 3-0:  Light level (0-15)
```

Using a `uint16_t` per voxel keeps a 16x16x16 chunk at exactly 8 KB, fitting in L1 cache on modern ARM chips.

**Chunk coordinate system**

```
World position  = ChunkCoord * CHUNK_SIZE + LocalCoord
ChunkCoord      = ivec3 (int32 x, y, z)
LocalCoord      = uvec3 (uint8 x, y, z), range [0, CHUNK_SIZE)
CHUNK_SIZE      = 16 (XZ), 16 (Y) — cubes, not tall columns
```

**Voxel storage (Struct-of-Arrays)**

```c
// One allocation per chunk, 16*16*16 = 4096 entries each
struct ChunkData {
    uint16_t blocks[4096];     // block id + meta + light — 8 KB
    uint8_t  skyLight[4096];   // sky light propagation — 4 KB
    uint8_t  blockLight[4096]; // emitter light — 4 KB
};                             // Total: 16 KB per chunk
```

**World graph (sparse hash map)**

```c
// Robin Hood open-addressing hash map
// Key: packed int64 from (x<<40 | y<<20 | z) masked to 20 bits each
// Value: ChunkData* (pointer into pool allocator)
HashMap<int64_t, ChunkData*> loadedChunks; // O(1) lookup
```

**Entity Component System (ECS)**

Use an archetype-based ECS with fixed-size component pools. Core archetypes:

- `[Transform, Velocity, AABB]` — dynamic objects
- `[Transform, MeshRef, LODLevel]` — static props
- `[Transform, Inventory]` — player

---

## 2. Chunk Management

### Parameters

```
VIEW_DISTANCE   = 8 chunks (128 m) — default mobile setting
CHUNK_SIZE      = 16x16x16 blocks
WORLD_HEIGHT    = 256 blocks = 16 chunk columns (Y slices)
LOAD_RING       = VIEW_DISTANCE + 1 (prefetch ring)
UNLOAD_RING     = VIEW_DISTANCE + 3 (hysteresis to prevent thrash)
```

### Load Priority Queue

Chunks are sorted by a priority score before being handed to the world generation thread pool:

```
priority = (1 / distance_squared) * camera_facing_bonus
camera_facing_bonus = dot(chunk_dir_normalized, camera_forward) * 0.5 + 1.5
```

This ensures chunks directly in front of the camera are generated first, minimising pop-in.

### Loading Pipeline (per-frame state machine)

```
[UNLOADED] ──request──> [QUEUED] ──gen_start──> [GENERATING]
                                                      │
                        [ACTIVE] <──mesh_done── [MESHING]
                            │
                        [DIRTY] ──remesh──> [MESHING]
                            │
                        [UNLOADING] ──save──> [UNLOADED]
```

States are stored as a `uint8_t` enum in a parallel array to `ChunkData` — no virtual dispatch.

### Threading Model

```
Main Thread:         Priority queue update, GL draw calls, physics tick
Gen Worker x2:       Noise evaluation, block placement (read-only noise)
Mesh Worker x2:      Greedy mesh + AO bake, uploads VBO via PBO
IO Worker x1:        zstd compress/decompress, file read/write
```

On mobile (4-8 cores), cap workers at `(core_count / 2) - 1` to leave headroom for the OS and GPU driver.

### Streaming Radius Calculation

Adjust `VIEW_DISTANCE` dynamically based on frame budget:

```
if frame_time > TARGET_MS * 1.1:
    VIEW_DISTANCE = max(4, VIEW_DISTANCE - 1)
if frame_time < TARGET_MS * 0.8 for 120 consecutive frames:
    VIEW_DISTANCE = min(MAX_VIEW_DISTANCE, VIEW_DISTANCE + 1)
```

### Chunk Unloading

Unloading is deferred — a chunk marked for unload waits 3 seconds before the save/free happens. If the player moves back toward it, the ticket is cancelled. This prevents I/O thrash when a player oscillates near a chunk boundary.

---

## 3. Rendering Pipeline

### Mesh Generation — Greedy Meshing

Greedy meshing reduces face count by merging coplanar, same-type faces into quads.

**Algorithm per chunk per axis (6 passes total)**

```
For each slice S perpendicular to axis A:
  1. Build a 16x16 boolean mask: mask[u][v] = face visible and not yet merged
  2. For each unvisited true cell (u0, v0):
     a. Expand right until mask[u][v0] is false or block type changes → width W
     b. Expand down until entire row [u0..u0+W][v] matches → height H
     c. Emit one quad at (u0, v0, S) of size (W, H)
     d. Mark all W*H cells as visited
```

Greedy meshing typically achieves a 6-10x reduction in face count for typical terrain.

**Vertex format (12 bytes per vertex)**

```c
struct Vertex {
    int16_t x, y, z;      // 6 bytes — chunk-local coords, fixed point *4
    uint16_t uv_packed;    // 2 bytes — atlas UV packed as 8.8 fixed point
    uint8_t  ao;           // 1 byte  — 4 corners packed as 2 bits each
    uint8_t  light;        // 1 byte  — sky(4 bits) | block(4 bits)
    uint8_t  normal_id;    // 1 byte  — 0-5 face direction index
    uint8_t  padding;      // 1 byte
};                         // Align to 12 bytes, fits 4 in a cache line
```

Using `int16_t` positions keeps the vertex buffer small. World transform is applied in the vertex shader using a per-draw chunk origin uniform.

### Texture Atlas

- Single 2048x2048 RGBA atlas (16 MB uncompressed, ~4 MB ASTC 6x6)
- 16x16 px tile grid = 128x128 = 16,384 tile slots (well beyond v1 needs)
- Mipmap bias set to +0.5 to reduce texture shimmer on mobile
- Use **ETC2/EAC** on Android and **ASTC 6x6** on Apple Silicon / modern Qualcomm

### Culling Strategy

**Frustum culling** — per chunk, test chunk AABB against 6 frustum planes. Skip entire chunk if outside. Cost: ~36 float multiplies per chunk, negligible.

**Occlusion culling** — use a software depth pyramid (Hi-Z):
1. Rasterize last frame's depth buffer into a 4-level mip pyramid on the CPU (256x256 top level).
2. For each chunk AABB, project and test against the pyramid depth.
3. Reject if AABB is entirely behind the stored depth. ~70% of underground/hidden chunks culled this way.

**Face culling** — during mesh generation, skip any face shared with an opaque neighbour block. This is the most impactful cull and eliminates all interior geometry.

**Back-face culling** — enabled globally in the GPU rasteriser state.

### Level of Detail (LOD)

Mobile cannot afford per-voxel LOD at distance. Use a two-tier approach:

**Tier 1 (chunks 0-4 away):** Full greedy mesh, per-block detail.

**Tier 2 (chunks 5-8 away):** Replace chunk mesh with an **impostor billboard** or a **coarse 4x4x4 downsampled mesh** (one voxel per 4x4x4 region using the dominant block type). Pre-generated in the mesh worker. Visual error is acceptable at that distance on a phone screen.

LOD meshes are stored as a second VBO slot per chunk. When a chunk transitions LOD, blend alpha over 0.5 seconds to avoid pop.

### Draw Call Batching

All chunks at the same LOD tier share a single shader program. Sort by texture/shader, then issue indirect draw calls (via `glMultiDrawElementsIndirect` on OpenGL ES 3.1+ / `MTLIndirectCommandBuffer` on Metal). Target: fewer than 200 draw calls per frame total.

### Shader Pass Order

```
1. Shadow pass (directional sun, 1 cascade, 1024x1024)
2. Opaque geometry pass (chunk meshes + entities)
3. Transparent pass (water, glass — alpha sorted back-to-front)
4. Post-process pass (tone mapping, FXAA, vignette)
```

---

## 4. Mobile-Specific Optimizations

### GPU Constraints

**Tile-Based Deferred Rendering (TBDR) — iOS/Android**

Most mobile GPUs (Apple A-series, Qualcomm Adreno, ARM Mali) are tile-based. To exploit this:

- Avoid mid-frame framebuffer reads (breaks tile cache, causes expensive resolves).
- Use `glInvalidateFramebuffer` / `MTLRenderPassDescriptor.storeAction = .dontCare` for depth and stencil after each pass — this prevents the driver from storing unused buffers to DRAM.
- Minimise render pass count. Combine shadow + opaque into a single encoder where the platform supports it.
- Prefer `LOAD_OP_CLEAR` for every pass to allow the tile engine to skip tile loads.

**Draw Call Budget**

Target: 150-200 total draw calls at 60 fps. Chunk indirect batching stays within this.

**Vertex throughput**

Target: fewer than 200K triangles per frame. At 8-chunk view distance and aggressive culling, greedy mesh output is typically 80K-130K triangles for open outdoor terrain.

### Memory Budget

```
Device Tier    RAM Budget   Texture Budget   Chunk Budget
Low-end        256 MB       64 MB            32 chunks loaded
Mid-range      512 MB       128 MB           64 chunks loaded
High-end       1 GB         256 MB           128 chunks loaded
```

Detect tier at startup using `totalMemory` / `GL_MAX_TEXTURE_SIZE` heuristics and set `MAX_LOADED_CHUNKS` accordingly.

**Chunk Pool Allocator**

Pre-allocate a fixed pool at startup: `pool[MAX_LOADED_CHUNKS]` of `ChunkData`. No `malloc` at runtime for chunk data. Pool index stored in the hash map as the value.

### Battery Preservation

**Frame rate governor**

```
Activity                Framerate cap
In menu / paused        15 fps
Slow exploration        30 fps
Active play             60 fps
```

Use `CADisplayLink.preferredFramesPerSecond` on iOS and `SwapInterval` / `android.view.Choreographer` on Android to enforce caps. Do not spin the render loop uncapped.

**Background throttling**

When the app is backgrounded, immediately halt all worker threads (`thread.suspend()` / condition variable) and stop the render loop. Resume on foreground. This prevents draining battery when the game is minimised.

**Thermal management**

Poll `ProcessInfo.thermalState` (iOS) or `PowerManager.getThermalHeadroom` (Android API 30+). If thermal state is `serious` or `critical`:

- Reduce `VIEW_DISTANCE` by 2
- Drop framerate cap to 30
- Disable ambient occlusion bake
- Reduce shadow cascade resolution to 512x512

**GPU sleep**

After the final present call, avoid keeping the GPU busy with unnecessary CPU-side work that triggers implicit synchronisation. Use triple-buffered command buffers to decouple CPU and GPU timelines.

### CPU Profiling Budget (per frame at 60 fps = 16.6 ms)

```
Task                      Budget
Chunk visibility update   0.5 ms
Draw call encoding        2.0 ms
Physics tick              1.5 ms
Mesh upload               1.0 ms
Input + game logic        1.0 ms
OS + driver overhead      2.0 ms
GPU (parallel)            10.0 ms
Margin                    2.6 ms
```

---

## 5. Physics and Collision

### Design Constraints

Full rigid-body simulation is too expensive on mobile for a voxel world. Use a **custom AABB sweep** system with no physics library dependency.

### Broad Phase

Chunks within 2 block radii of any dynamic entity are registered in a **per-column spatial hash**:

```
key = (chunk.x * 1000003) ^ (chunk.z)   // column-only, Y unlimited
```

Only blocks flagged `IS_SOLID` contribute collision geometry. Pre-compute a `uint64_t solidMask[16]` per chunk (one bit per XZ column per Y slice) for rapid early rejection.

### Narrow Phase — Swept AABB

For each dynamic entity per physics tick (20 ms):

```
1. Compute displacement delta = velocity * dt
2. Sweep entity AABB along delta using continuous collision:
   a. Test X axis first: find earliest block face hit, clip velocity.X
   b. Test Z axis: same
   c. Test Y axis: same (gravity applied here)
3. Resolve overlap: push entity out of penetrating block by minimum separation vector
4. Update grounded flag: entity is on_ground if Y sweep found a collision downward
```

**Sweep precision:** Cast the AABB as 4 corner rays (bottom face) and 1 central ray. Cull to blocks in the swept volume's AABB. Max 27 blocks tested per axis for a human-sized entity.

### Raycasting (block picking, projectiles)

Use the **DDA (Digital Differential Analyzer)** algorithm:

```python
# Traverse voxels along a ray from origin in direction dir
# Returns first solid block hit, face normal, and distance
def raycast(origin, dir, max_dist):
    step = sign(dir)
    tDelta = abs(1.0 / dir)    # distance to traverse one voxel per axis
    tMax = (floor(origin) + (step*0.5+0.5) - origin) / dir
    while dist < max_dist:
        axis = argmin(tMax)
        tMax[axis] += tDelta[axis]
        pos[axis] += step[axis]
        if isSolid(pos): return hit
```

DDA traverses only the exact voxels the ray passes through. Typical pick-distance of 8 blocks tests at most 40 voxels.

### Collision with Special Blocks

- **Slabs (half-height):** Treated as 0.5-height AABB for collision but 1.0-height for rendering.
- **Stairs:** Decomposed into two AABBs (step + riser).
- **Ladders/Vines:** Entity ignores gravity when `IS_CLIMBABLE` block occupies entity AABB.
- **Water:** Override gravity with buoyancy: `gravity *= 0.1`, apply drag `velocity *= 0.7` each tick.
- **Triggers (pressure plates):** Non-solid, use a separate overlap test list updated every 3 ticks.

---

## 6. World Generation

### Noise Stack

All noise evaluated using **FastNoise2** (SIMD-accelerated, MIT license). Evaluation is per-column (XZ), then per-block (Y carving).

**Layer 1 — Continent shape (low frequency)**

```
base_height = SimplexFractal(x*0.001, z*0.001, octaves=4, gain=0.5, lacunarity=2.0)
             scaled to [48, 96] block range
```

**Layer 2 — Local terrain (medium frequency)**

```
local_height = base_height + SimplexFractal(x*0.01, z*0.01, octaves=6) * 24
```

**Layer 3 — Erosion mask**

```
erosion = Cellular(x*0.005, z*0.005, distance_mode=F2-F1)
terrain_height = lerp(local_height, flat_plains_height, erosion)
```

**Layer 4 — Cave carving (3D)**

```
cave_density = Simplex3D(x*0.03, y*0.03, z*0.03) + Simplex3D(x*0.06, y*0.06, z*0.06)*0.5
if cave_density > 0.6 and y < terrain_height - 4:
    block = AIR
```

**Layer 5 — Biome assignment**

Use 2D Voronoi noise to assign biome per column. Biomes:
- Plains, Forest, Desert, Snowy Tundra, Ocean, Mountains

Biome determines: surface block type, tree density, grass colour tint, mob spawn table.

### Chunk Generation Order

```
Phase 1 (Gen Worker): Terrain heightmap + biome map for chunk column
Phase 2 (Gen Worker): Block fill per Y slice from heightmap
Phase 3 (Gen Worker): Cave carving pass
Phase 4 (Gen Worker): Ore placement (seeded hash, no noise needed)
Phase 5 (Gen Worker): Structure placement (trees, boulders) — requires 3x3 chunk context
Phase 6 (Mesh Worker): Light propagation (BFS flood fill for sky + block light)
Phase 7 (Mesh Worker): Greedy mesh + AO bake → VBO upload
```

Phases 1-5 are independent per chunk column. Phase 5 needs neighbours (use a "feature chunk" flag: mark chunks as `FEATURES_PENDING` until all 8 horizontal neighbours have completed Phase 4).

### Structure Placement

Structures (trees, dungeons) use a **chunk seed** derived from `xxHash(world_seed ^ chunk_x ^ chunk_z * 2654435761)`. This makes placement deterministic without coordinating between threads.

For multi-chunk structures (e.g., villages):
- Decide placement in the "anchor" chunk (lowest-X, lowest-Z corner).
- Write blocks into neighbour chunks via a deferred **structure buffer** — a thread-safe queue of `(WorldPos, BlockID)` pairs consumed before meshing.

---

## 7. File/Save System

### Region File Format

Inspired by Minecraft's Anvil format but simplified for mobile.

**Region file:** covers a 32x32 column area = 1024 chunk columns per file.

```
File: region_<rx>_<rz>.vox

Header (4096 bytes):
  uint32_t offsets[1024];   // byte offset of each chunk column's data, 0 = not saved
  uint32_t lengths[1024];   // compressed data length in bytes

Chunk data (variable, zstd compressed):
  Per chunk column (16 Y slices):
    uint8_t  version;
    uint16_t block_count;     // non-air blocks, for fast empty check
    uint8_t  palette_size;    // number of unique block types in this chunk
    uint16_t palette[palette_size]; // block IDs used
    uint8_t  indices[4096];   // palette index per voxel (if palette_size <= 256)
    uint16_t entities_len;
    uint8_t  entities[entities_len]; // MessagePack-encoded entity list
```

**Palette encoding** reduces per-chunk storage by 50-80% for typical terrain (most chunks use fewer than 16 unique block types).

### Compression

- Use **zstd** with compression level 1 (fastest). Level 1 achieves 60-70% reduction on voxel data with negligible CPU cost.
- On iOS, use `libcompression` with `COMPRESSION_ZSTD` to avoid bundling a third-party library.
- Compression happens entirely on the IO Worker thread — never blocks the main thread.

### Save Triggers

```
On chunk unload:     save if chunk is dirty (player modified blocks)
On app background:   save all dirty chunks immediately (synchronous flush)
On periodic timer:   every 60 seconds, save dirty chunks in background
On crash (signal):   install SIGSEGV/SIGABRT handler to attempt emergency save
```

### Player Data File

A separate `player.dat` file stores:

```json
{
  "position": [x, y, z],
  "rotation": [yaw, pitch],
  "health": 20,
  "inventory": [...],
  "world_seed": 1234567890,
  "game_time": 12340,
  "version": 1
}
```

Serialised as **MessagePack** (compact binary) wrapped in a thin JSON-compatible envelope for debuggability. Write atomically: write to `player.dat.tmp` then rename (POSIX rename is atomic on all target file systems).

### Cloud Sync

For optional iCloud / Google Play Games sync:

- Treat save files as opaque blobs — compress entire region directory into a `.tar.zst` archive.
- Upload the archive when the player exits. Max save size target: 10 MB for a typical world.
- Conflict resolution: prefer the save with the later `last_played_timestamp` field.

---

## 8. Technology Stack Recommendations

### Language

**C++ (C++17 or C++20)** with a thin scripting layer.

Rationale: maximum control over memory layout and threading, no GC pauses, direct access to SIMD intrinsics and platform APIs. C++ is the only viable choice for a production voxel engine that needs to hit 60 fps on constrained mobile hardware.

For game logic / modding scripting: **Lua 5.4** via sol3 bindings. Lua adds ~200 KB to the binary and has deterministic GC.

### Graphics API

| Platform | Primary API | Fallback |
|---|---|---|
| iOS 12+ | Metal (via MoltenVK-free path) | — |
| Android (Vulkan capable) | Vulkan 1.1 | OpenGL ES 3.1 |
| Android (legacy) | OpenGL ES 3.0 | OpenGL ES 2.0 (limited) |

**Recommendation:** Use **bgfx** as a thin graphics abstraction layer. bgfx supports Metal, Vulkan, OpenGL ES, and D3D11/12 from a single API, is MIT licensed, has no runtime allocations in hot paths, and is proven in production (used by Minecraft Education Edition). This avoids maintaining two separate renderer backends.

Alternatively, **SDL3 + OpenGL ES 3.1** is simpler for a solo team and sufficient for the feature set described.

### Math Library

**GLM** (OpenGL Mathematics) — header-only, SIMD-optimised, MIT licensed. Use `glm::aligned_vec4` to ensure 16-byte alignment for NEON/SSE operations.

### Noise Library

**FastNoise2** — SIMD (NEON on ARM) accelerated, MIT licensed, supports all needed noise types. Benchmarks show 10-50x speedup vs scalar FastNoiseLite for terrain generation.

### Compression

**zstd** (Facebook / BSD license) or platform `libcompression` on iOS. zstd 1.5+ includes ARM NEON acceleration.

### Build System

**CMake 3.25+** with **Ninja** backend. Use toolchain files for cross-compilation to iOS (via Xcode toolchain) and Android (via Android NDK r26+).

### Dependency Management

**vcpkg** in manifest mode (`vcpkg.json`) for all third-party libraries. Checked in to the repo alongside the engine.

### Asset Pipeline

**Python 3.11** scripts (run at build time, not bundled) for:
- Texture atlas packing (Pillow + rectpack2D)
- ASTC/ETC2 transcoding (ARM `astcenc` or Google `etc2comp`)
- Block definition compilation (TOML → binary table)

### Profiling

- **iOS:** Xcode Instruments (Metal GPU Timeline, Memory Graph)
- **Android:** Android GPU Inspector (AGI), Perfetto for systrace
- **In-engine:** A minimal `FrameMarker` that writes `chrome://tracing` JSON — drop-in on all platforms, zero external dependency.

### Testing

- **GoogleTest** for unit tests on chunk math, noise, and save format.
- **CTest** integration in CMake for CI.
- A headless renderer mode (`--headless` flag) that runs on Linux/macOS for automated regression tests without a mobile device.

---

## Implementation Sequencing (Milestone Plan)

### Milestone 0 — Foundation (Weeks 1-3)
- CMake project structure, bgfx integration, basic window on iOS + Android.
- Block data tables, chunk data structure, pool allocator.
- Flat world generator (no noise), greedy mesher, basic forward renderer.
- **Target:** render a flat stone world at 60 fps with no culling.

### Milestone 1 — Core Loop (Weeks 4-7)
- Frustum culling, face culling during mesh gen.
- Threaded world generation with FastNoise2.
- Chunk streaming (load/unload within view distance).
- AABB player collision and gravity.
- Block placement and destruction.
- **Target:** walk around a procedural world, place/break blocks.

### Milestone 2 — Mobile Polish (Weeks 8-11)
- LOD tier 2 impostors for distant chunks.
- Hi-Z occlusion culling.
- ASTC/ETC2 texture compression in build pipeline.
- Battery frame-rate governor.
- Thermal throttle handler.
- zstd save/load with region file format.
- **Target:** stable 60 fps on mid-range Android (Snapdragon 765G), 30 fps on low-end.

### Milestone 3 — Content Systems (Weeks 12-16)
- Biome system, multi-layer noise stack.
- Structure generation (trees, caves, ores).
- Water physics.
- Lighting (sky + block light BFS propagation).
- Ambient occlusion baking.
- **Target:** visually compelling world, full light model.

### Milestone 4 — Production Hardening (Weeks 17-20)
- Cloud save integration.
- Crash recovery save handler.
- In-engine profiler overlay.
- Memory budget enforcement at runtime.
- Automated headless CI test suite.
- **Target:** ship-ready engine foundation.

---

## Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Mesh generation too slow on mid-range Android | High | High | Profile early (M0), SIMD-optimise inner loop, increase thread count |
| zstd binary size unacceptable on iOS | Medium | Medium | Use platform `libcompression`, saves ~300 KB |
| bgfx API surface unfamiliar | Medium | Low | Spike 1 week in M0, fallback to SDL3+GLES |
| Thermal throttle causes visible stutter | Medium | High | Implement thermal handler in M2, test on physical device |
| Save file corruption on app kill | Low | High | Atomic rename + write-ahead log for critical player data |
| LOD pop-in noticeable on high-DPI screens | Medium | Medium | Alpha blend LOD transition over 0.5 s, tune per device |

---

## Critical Source Files (Implementation Priority Order)

1. **`src/world/ChunkData.h`** — Core data structure defining the 16-KB SoA chunk layout, pool allocator interface, and block ID bit-field encoding. Every other system depends on this contract.

2. **`src/world/ChunkManager.cpp`** — The chunk streaming state machine, priority queue, and thread dispatch logic. Highest-risk system; must be proved stable before the renderer or physics can be built on top of it.

3. **`src/render/MeshBuilder.cpp`** — The greedy meshing algorithm and vertex format packing. Mesh throughput directly determines whether the engine hits 60 fps on mobile.

4. **`src/world/WorldGen.cpp`** — FastNoise2 integration and the multi-phase generation pipeline. Determines world quality and generation latency feeding directly into the chunk streaming budget.

5. **`src/io/SaveSystem.cpp`** — Region file format, zstd compression, and atomic write logic. Data integrity failures are the highest user-impact bugs in any voxel game.
