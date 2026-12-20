---
name: roblox-blender-pipeline-director
description: Route Roblox 3D models, anime-fight animations, and custom VFX meshes/flipbooks into Blender by default (or to any app the project owner explicitly specifies), orchestrating roblox-highcraft-model-director, roblox-anime-animation-director, roblox-anime-vfx-director, and luau-movement-combat-auditor for clean Roblox Studio import. Use whenever planning, generating, or exporting multi-discipline Roblox assets with any AI model.
license: MIT
metadata:
  author: luau-movement-combat-skills
  version: "0.4.0"
---

# Roblox Blender Pipeline Director

Honor the project owner's explicit tool instructions first. Whenever the owner specifies an app (for example, Roblox Studio native parts, external texture tools, or Blender), execute that exact step in the requested app; when the owner asks for end-to-end assets without splitting apps, build models, animations, and custom VFX geometry/textures inside **Blender** first and export clean packages into Roblox Studio.

## 1. Owner App-Routing & Orchestration Gate
- Read the owner's prompt for explicit app assignments per asset type (`models`, `animations`, `VFX`, `runtime scripts`) and lock them in a routing table before generating any files or code.
- Load and enforce the matching companion skill for every discipline touched in the task:
  - **Models (`roblox-highcraft-model-director`):** Multi-part beveled silhouettes, sharp panel lines, clean pivots, and `Primary_`, `Trim_`, `Joint_`, `Emissive_`, `VFX_Socket_` naming.
  - **Animations (`roblox-anime-animation-director`):** Three-phase anticipation/impact/follow-through timing, hit-stop markers, parkour bank angles, and priority tiers.
  - **VFX (`roblox-anime-vfx-director`):** Four-stage anime layering (anticipation, impact frame, hero burst, aftermath) with high-contrast value ramps and leak-free cleanup.
  - **Runtime scripts (`luau-movement-combat-auditor`):** Strict-typed (`--!strict`) server validation, interrupt-safe constraints, and client VFX playback cleanup.
- Never silently drop a companion skill rule or substitute plain Roblox Studio primitives when Blender authoring is active.

## 2. Blender Authoring Workflow (Models, Animations & VFX)
- **Scene setup:** Set unit scale to metric matching the project's stud conversion, orient assets facing `-Y` forward with `+Z` up in Blender (mapped cleanly on export), and separate collections into `01_Models`, `02_Rig_And_Anim`, `03_VFX_Meshes`, and `04_Export`.
- **Models in Blender:** Build layered meshes with controlled bevel modifiers (`1-2` segments, angle-limited), weighted or flat-faceted normals so seam lines stay crisp, applied transforms (`Ctrl+A` scale/rotation), outward-facing normals, and clean UV layouts with non-overlapping islands.
- **Animations in Blender:** Animate on a verified `R6`, `R15`, or custom armature matching Roblox joint names, author crisp stepped/bezier curves (no flat linear keys) at `60` FPS, place pose markers for impact frames and VFX triggers, and store each move as its own named `Action` (idle, dash, wall-run left/right, combo hits, finisher).
- **VFX in Blender:** Sculpt custom twisted slash crescents, shockwave domes, energy rings, spiral beams, and stylized debris chunks with clean UV flow along the motion axis so scrolling textures animate seamlessly in Roblox Studio; bake high-contrast flipbook sprite sheets (impact flashes, ink bursts, curling smoke) with transparent backgrounds when frame-by-frame anime smears are requested.

## 3. Roblox Studio Export & Handoff
- Export static models and custom VFX meshes as clean `.fbx` (selected objects only, applied modifiers, smoothing preserved, no stray cameras or lights) and export rigs plus `Action` tracks cleanly for the Roblox Animation Editor.
- Deliver a concise import sheet mapping every exported file, bone/socket name (`VFX_Socket_*`), baked flipbook grid size (rows x columns, FPS), animation marker timestamps, and `--!strict` Luau client triggers that wire the Blender assets into Roblox Studio.
