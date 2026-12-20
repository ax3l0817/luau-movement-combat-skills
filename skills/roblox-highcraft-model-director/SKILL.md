---
name: roblox-highcraft-model-director
description: Enforce strict instruction-following when designing or generating high-craft Roblox 3D models in Blender or Roblox Studio using multi-part beveled silhouettes, crisp panel lines, clean pivots, and VFX sockets. Use when building props, weapons, armor, characters, bosses, or environment kits with any AI model.
license: MIT
metadata:
  author: luau-movement-combat-skills
  version: "0.3.0"
---

# Roblox High-Craft Model Director

Follow every explicit constraint in the user's prompt verbatim. Never collapse a detailed request into bare cubes, spheres, or ungrouped parts.

## 1. Instruction Compliance Gate
- List every constraint from the user prompt first (silhouette, proportions, sharp-yet-rounded edges, visible seam lines, palette, triangle budget, rig parts, and exclusions).
- Verify each item appears in the finished assembly or Blender/Luau script; flag any engine import limit explicitly instead of omitting features.

## 2. Layered Geometry & Sharp-Yet-Rounded Aesthetic
- Construct assets in three depth tiers:
  1. **Primary mass:** Core readable silhouette recognizable from far away in gameplay.
  2. **Secondary forms:** Overlapping armor plates, trim collars, ribs, guards, and recessed channels that cast crisp self-shadows.
  3. **Tertiary detail:** Vents, bolts, bevelled seam grooves, straps, and energy conduits concentrated around focal zones.
- Apply controlled bevels (`1-2` segments with angle limit) paired with weighted or flat-faceted normals so block forms keep sharp panel lines while edges catch clean specular highlights.

## 3. Rigging, Naming & Studio Export Readiness
- Separate static shell pieces, moving joints, emissive energy cores, and VFX attachment points using predictable prefixes (`Primary_`, `Trim_`, `Joint_`, `Emissive_`, `VFX_Socket_`).
- Place origins and pivots at true rotation axes (hilts, hinges, shoulders, ankles), apply scale before export, keep face normals outward, and configure collision fidelity cleanly so decorative trim never snags movement.
