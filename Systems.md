# Systems

One paragraph per subsystem: what works, what doesn't. Mirrors the README
status tables, with the practical details a user needs.

## Core (Keystone): ECS + scenes

Archetype ECS with generational IDs, chunk storage, and cached queries.
**Single-threaded and synchronous** — no job system, no custom allocators.
Scenes save/load with prefab support. There is no asset database; the Content
Browser reads project folders directly.

## BSR rendering + RHI

- **Metal** is the most complete backend (macOS, render + compute).
- **Vulkan** needs SPIR-V shader binaries, which don't ship in-tree — expect
  warnings/fallbacks until you compile them (`compile_vulkan_shaders.sh`).
- **DirectX 11** is raster-only; compute and storage bindings are unsupported.
- **Horizon lighting**: sun + point/spot/hemisphere + 4-tap PCF shadows work;
  Forward+ culling, contact shadows, and volumetrics don't exist yet.
- **Strata materials**: real format, codec, importer, per-draw upload, tested.
  Tier-2 lobes are mask-gated and partially wired.
- **Terrain (Terra)**: heightfield render + sculpt + raycast + Jolt heightfield
  collision. LOD values are stored, not yet used by the renderer.
- **Polaris** (CPU ray tracer): real AVX/BVH code with passing unit tests, but
  it is **not connected** to the editor or runtime — research code for now.
- **Vectra** (particles) and **Afterglow** (post-processing) are names only.

## Airborne (physics, Jolt)

Rigidbodies (1000+ at 60 FPS reported), terrain heightfields, raycasts, and a
full vehicle model (suspension, slip-based tires, wheel-bone auto-binding).
No soft bodies. A built-in fallback physics world exists for headless use.

## Motif (animation)

Imports rigs, skin weights, and clips (`AnimationClip.Sample()` interpolates),
but there is **no runtime playback controller**, no IK, no retargeting.
Skeletal vehicle export from Ease is not a complete path yet.

## Echo (audio)

Silent. Spatial math (attenuation, pan, Doppler, occlusion raycasts) is
computed, but zero audio-backend implementations exist, so nothing plays.

## Overthinking (AI)

Orphaned: brain/behavior classes exist, nothing ticks them. Treat as a
starting point, not a system.

## Networking (LHO)

Legacy EOS lobby/replication code works as far as it goes; there is **no
client prediction or server reconciliation**. The LHO rewrite is planned, not
started. EOS needs real IDs in `Config/EOS.ini` (it ships with placeholders).

## BlueSky Runtime

`BlueSkyRuntime/` is the standalone player: same world, terrain, physics, and
TeaScript as the editor, minus the editor UI. No separate renderer, no audio
backend. Launch with `--scene`, `--mode`, `--multiplayer`, width/height flags
(see its README).
