# BlueSky Engine Docs

A game engine in C# (.NET 8) — custom ECS, three graphics backends, Jolt physics,
its own scripting language, and a Blender-to-engine asset pipeline. Built to make
advanced graphics run on weak hardware.

> These docs describe what the engine **actually does today**. For the
> feature-by-feature status table, see the README. Numbers marked
> "reported" are historic claims without a reproducible in-tree benchmark.

## Start here

- [[Getting Started]] — install, build, run, your first project
- [[Editor Guide]] — panels, viewport, inspectors, debug views
- [[Import Pipeline]] — Blender Ease → `.stratapack` → engine
- [[TeaScript]] — the scripting language: syntax, callbacks, bindings
- [[Systems]] — what each subsystem can and cannot do yet
- [[Troubleshooting]] — known issues, crash logs, common failures

## Background reading

- [[Story|Home-page-of-the-Wiki!]] — why this engine exists (author's notes)
- `StrataEngine.md`, `StrataPackPlan.md`, `StrataForgePlan.md` in the repo root —
  the material system doctrine, the import contract, and the asset-tool plan
- `Blender/README.md` — the Ease addon workflow
- Medium walkthrough linked in the README
