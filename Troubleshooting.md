# Troubleshooting

## The view-dependent dark spot on meshes (open investigation)

A dark patch with radial streaks appears on car meshes and moves as the camera
orbits. Current evidence (all via viewport `Dbg:` views, **compared at the same
camera** — orbiting between shots invalidates view-dependent tests):

- Albedo clean, shadow factor 1.0, normals smooth, baked AO 1.0
- Below-horizon reflections already softened (ground blend lifted, horizon AO
  floored) — didn't fix it
- The uniform sun path contributes ~nothing scene-wide while the sun vector on
  CPU is healthy, which points at sun-uniform delivery on GPU or per-mesh
  normal orientation from the pack pipeline

If you're hunting it: park the camera on the artifact, screenshot
`Dbg:Lit` + `Dbg:Sun` without moving, and copy the `[Viewport] sun=(…)`
console line plus the `[Strata] Draw … mask=0x…` line for the mesh.

## Crash on startup / `bluesky_crash.log`

`Program.Main` catches fatal exceptions and writes `bluesky_crash.log` next to
the binary. Known fixed crash: narrow dock panels passing negative widths to
sliders (now clamped + tested). If you crash, the log's first 5 lines name the
panel and control.

## Vulkan warns about missing shaders

Normal: no `.spv` binaries ship in-tree. Build them with
`BlueSkyEngine/Editor/Shaders/compile_vulkan_shaders.sh`, or run on Metal/DX11.

## Nothing renders / black viewport on Linux

Needs an X11 display (XWayland under Wayland). Missing Vulkan drivers produce
the RHI-discovery error naming the available backends — install
`vulkan-tools`/`libvulkan-dev` and retry.

## Pack import fails loudly

By design. Read the exact field the 12-check validator names (magic, version,
header/payload bounds, blob `offset + size`, index ranges, slot validity, JSON,
overflow, truncation), fix the export in Blender (Ease **Check** panel flags
the same issues pre-export), and re-export. Never hand-edit a `.stratapack`.

## Build errors after pulling

Metal shaders compile during the build (`xcrun metal`); a stale
`viewport_3d.metallib` after editing `.metal` means the build didn't rerun that
target — `dotnet build` again. If C# errors reference a missing member after a
Strata change, the usual cause is `StrataMaterial` gaining a field that
`StrataSurfaceUpload.SurfaceParams` doesn't forward yet.
