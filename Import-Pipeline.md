# Import Pipeline

There is exactly one way meshes enter the engine: **Blender + Ease → one
`.stratapack` → the engine's importer**. The old FBX/GLTF/OBJ/MTL parsers were
deleted. The engine never reads those formats directly anymore.

## Ease (the Blender addon — not a renderer)

Install `Blender/BlueSkyEngineEase.zip` in Blender → Preferences → Add-ons
(Blender 4.0+, needs NumPy; Pillow for image textures). A **BlueSky** tab
appears in the 3D View sidebar (`N`).

Workflow per export:

1. Select objects (or whole scene), set export scale.
2. **Preview** — frames the export set in Material Preview.
3. Keep **Bake complex color graphs** on for procedural/mixed materials (Ease
   bakes them with Cycles; needs a UV map or it makes a temporary smart-UV).
4. **Check** — read-only report (errors/warnings/info); click a row to select
   the offending object. Fix issues in Blender, check again.
5. **Export** — writes one `.stratapack`. Failures keep the previous pack.

What Ease understands: evaluated mesh (modifiers applied), Principled BSDF
scalars, direct image links (one Normal Map level unwrapped), RGBA8 albedo /
normal / packed-RMA textures, per-slot material groups. Procedural *color*
gets baked; other procedural channels fall back to scalars with a warning.
Sequences and UDIMs are skipped in v1.

## The `.stratapack` contract

`STRATAPK` magic + version + JSON header + binary payload. The header declares
`meshes[]`, `surfaces[]` (linear-space colors + scalars), `textures[]` with
explicit colorspace per slot, plus baked AO/bent-normal blobs. The importer
runs 12 validation checks and fails loudly on corrupt packs — a bad pack never
produces a wrong mesh.

Import converts the pack into engine files: one mesh `.blueskyasset` plus
`Materials/StrataFiles/*.stratamat`, `Materials/Textures/*`, and `strataSlot`
links. The pack itself is a transfer format and doesn't stay in the project.

## Material model (Strata, short version)

One material = albedo (linear) + metallic + roughness + AO + alpha + an
11-bit feature mask (baked AO, detail normals, wrap, clearcoat, sheen…).
Shaders compile one variant per mask value in use. Colorspace is decided once
by the importer and preserved; the runtime never guesses from slot names.

Full spec: `StrataPackPlan.md`. Material doctrine: `StrataEngine.md`.
