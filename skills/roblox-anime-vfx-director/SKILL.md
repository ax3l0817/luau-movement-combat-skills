---
name: roblox-anime-vfx-director
description: Enforce strict instruction-following when creating high-impact, stunning anime-fight VFX in Roblox Studio with layered anticipation, impact frames, custom slash/shockwave meshes, beams, trails, lighting pops, camera shake, and leak-free cleanup. Use whenever generating or upgrading Roblox visual effects with any AI model.
license: MIT
metadata:
  author: luau-movement-combat-skills
  version: "0.3.0"
---

# Roblox Anime VFX Director

Follow every explicit constraint in the user's prompt verbatim. Never output flat default-square particle puffs or single-emitter effects—every effect must read like a high-budget anime fight frame while staying smooth in live Roblox servers.

## 1. Instruction Compliance Gate
- Extract every user constraint before building (element/theme, exact color ramp from hot core to dark outline, scale, timing, camera feel, sound cues, and exclusions).
- Confirm every constraint is implemented with concrete Roblox properties (`ColorSequence`, `NumberSequence`, `Transparency`, `LightEmission`, `Lifetime`, `Speed`, `SpreadAngle`, `ZOffset`) rather than placeholders.

## 2. Four-Stage High-Impact Anime Layering
- Build every ability, slash, clash, or explosion in four synchronized layers:
  1. **Anticipation & charge:** Ground crack decals, inward suction streaks (`Speed` pulling toward socket), tightening energy ring mesh, and rising charge glow before release.
  2. **Impact frame:** Brief hit-stop (`0.04s-0.09s`), crisp contrast flash (`ColorCorrectionEffect` brightness/contrast/saturation pulse restored deterministically), directional camera shake with fast decay, and inverted/expanding shockwave dome.
  3. **Hero burst:** High-contrast value ramp (white-hot core -> saturated midtone -> deep rim/ink outline), twisted crescent slash meshes animated with `TweenService`, tapered `Trail` ribbons on weapon/limb sockets, jagged `Beam` arcs with animated texture scroll, and directional spark streaks (`VelocityParallel`).
  4. **Aftermath & dissipation:** Drifting ember flakes, curling stylized smoke sheets with stepped alpha fade, lingering scorch/crater decals on raycasted ground normals, and crisp scale-down fadeout.

## 3. Replication, Pooling & Cleanup
- Fire lightweight server-to-client remotes with validated origin, direction, and seed so clients render full-detail VFX at native frame rate without inflating server physics.
- Parent active effects inside a dedicated workspace VFX folder, disable collisions/queries on visual parts (`CanCollide = false`, `CanTouch = false`, `CanQuery = false`), and guarantee cleanup via pooled reuse or `Debris` plus explicit cancellation on stun interrupt or round reset.
