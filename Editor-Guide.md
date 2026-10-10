# Editor Guide

## Panels

- **World Outliner** — every entity in the scene, plus `DirectionalLight`,
  `SkyAtmosphere`, `PostProcessVolume`. Click to select.
- **Viewport** — the 3D view. `W`/`E`/`R` switch move/rotate/scale gizmos.
- **Details** — inspector for the selected entity: transform, meshes, TeaScript,
  physics, car controller, network manager, spawn point. Add components with the
  `+ Add …` buttons at the bottom.
- **Content Browser** — project files. Drag a `.blueskyasset` into the viewport
  to spawn it. Drag a `.bseprefab` onto a Network Manager's Player Prefab field.
- **Output Log** — console. Watch it when imports misbehave.
- **Strata** — live material configurator (sliders/toggles for the selected
  material). Basic on purpose; not a node editor.

## Viewport toolbar and debug views

The `Dbg:` button cycles the renderer's diagnostic views. **Compare screenshots
at the same camera** — orbiting between shots invalidates view-dependent tests:

| Mode | Shows | A dark/shading bug visible here means… |
|------|-------|----------------------------------------|
| Lit | full shading | baseline |
| Nrm | world-space normals | pinched/wrong colors → bad mesh normals |
| Unl | raw albedo | visible → bad texture/albedo data |
| Shd | shadow factor (white = lit) | dark → shadow acne |
| AO | baked-AO factor (white = 1) | dark → bad AO data in RMA.B |
| Dir | sun-driven direct only | black everywhere → sun path dead |
| Env | ambient/IBL only | isolates sky reflections |
| Sun | sun NdotL only | black on sun-facing surfaces → normals-vs-sun mismatch |

## Making a drivable car

1. Import the car pack, drag it into the viewport, select it.
2. Details → **Add Physics**: Mass `1400`, Use Gravity on.
3. Add a **Box** collider around `(2, 1.2, 4.5)`.
4. **Add Car Controller** (defaults work). It auto-possesses — drive with WASD.
5. Wheels: name wheel bones `FR, FL, RR, RL` in Blender and they bind automatically.
6. Optional: attach a `.tea` script for HUD/telemetry (see [[TeaScript]]).

## Terrain

**+ Create Terrain**, select it, sculpt in Details (Raise/Lower/Smooth/Flatten/
Noise/Erode, radius + strength). Terrain collides with physics automatically.
`ChunkSize`/`LodCount` are stored but the renderer currently draws the full mesh.

## Play mode

**Run** enters play mode (physics + scripts live), **Pause** freezes it,
**Stop** restores the pre-play scene snapshot. **Play Standalone** launches the
separate runtime build.
