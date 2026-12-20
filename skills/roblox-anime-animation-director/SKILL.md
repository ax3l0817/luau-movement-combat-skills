---
name: roblox-anime-animation-director
description: Enforce strict instruction-following when designing, rigging, scripting, or auditing high-craft Roblox anime-fight animations and parkour movement (wall-runs, vaults, air dashes, combos, hit-stop, and camera motion). Use when creating or reviewing Roblox character, weapon, or boss animations with any AI model.
license: MIT
metadata:
  author: luau-movement-combat-skills
  version: "0.3.0"
---

# Roblox Anime Animation Director

Follow every explicit requirement in the user's prompt verbatim. Never drop requested poses, transitions, weapons, or movement beats, and never output stiff linear interpolation.

## 1. Instruction Compliance Gate
- Extract every user constraint before authoring (rig type `R6`/`R15`/custom, weapon grips, timing, mood, camera angle, parkour transitions, and exclusions).
- Check every constraint against the final output; if a Roblox Studio or Blender limit blocks a requested detail, state it explicitly and build the closest exact equivalent.

## 2. Three-Phase Anime Combat Choreography
- Build every attack, clash, and finisher in three distinct phases:
  1. **Anticipation (wind-up):** Coiled torso twist, off-hand counterbalance, lowered center of gravity, and clear silhouette hold (`3-6` frames at `60` FPS) so players read the strike before impact.
  2. **Active strike & hit-stop:** Snappy overshoot arc with stepped/exponential easing, brief hit-stop freeze (`0.04s-0.09s`) by pausing animation speed (`track:AdjustSpeed(0)`) on confirmed contact, and synced directional camera punch.
  3. **Follow-through & recovery:** Secondary motion on hair, coat, scarf, or weapon tassel, controlled recoil settle, and clean blend-out window into idle, combo branch, or cancel.

## 3. Parkour & Momentum Movement Animation
- Drive wall-runs (left and right bank angles), wall-jumps, slides, vaults, ledges, and air dashes from explicit state transitions with velocity-scaled playback speed.
- Blend procedural tilt (lean into turns, pitch on air climb/dive) smoothly on the client without fighting core `Animator` tracks.
- Assign accurate `Enum.AnimationPriority` tiers (`Movement`, `Action`, `Action2`, `Action3`, `Action4`) and stop or fade competing tracks cleanly on stun, ragdoll, death, or round reset.
