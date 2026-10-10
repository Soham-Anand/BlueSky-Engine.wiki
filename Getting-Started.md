# Getting Started

## Prerequisites

- **.NET 8.0 SDK** or higher (`dotnet --version`)
- macOS: Xcode command line tools — Windows: Visual Studio 2022 or Build Tools
- Linux: Vulkan drivers and an X11 display (Wayland needs XWayland)

## Build and run

```bash
git clone https://github.com/Soham-Anand/BlueSky-Engine.git
cd BlueSky-Engine
dotnet build ./BlueSkyEngine/BlueSkyEngine.csproj
./launch-bluesky.sh        # macOS / Linux
# Windows:
dotnet run --project ./BlueSkyEngine/BlueSkyEngine.csproj
```

The standalone game runner (no editor UI) is `./launch-runtime.sh`.

## Your first project

1. Launch the editor → **New Project**
2. Pick a template (Blank, 3D Scene, …), name it, choose a location
3. Open the Content Browser, import a `.stratapack` (see [[Import Pipeline]])
4. Drag the asset into the viewport, press **Run**

## Project layout

A BlueSky project is a folder with `Assets/` (models, materials, `.tea` scripts)
and `Config/`. Scenes serialize to disk with prefab support; the Content Browser
reads the folders directly — there is no central asset database, so moving files
around with the OS file browser is safe as long as you keep sidecars together.

## Run the test suite

```bash
dotnet run --project ./BlueSkyEngine/BlueSkyEngine.csproj -- --test
```

17 suites (ECS, TeaScript, physics/vehicle, Polaris SIMD, Strata codec/pack/
importer, networking, editor stability). A green run ends with
`ALL ENGINE SUBSYSTEM TESTS PASSED`. Coverage is Strata-heavy; treat the rest
as smoke tests.
