---
name: luau-movement-combat-auditor
description: Audit Roblox Luau movement, dash, hitbox, stun, cooldown, and round-state scripts for server-side validation, desync bugs, stuck physics constraints, and connection leaks. Use when reviewing, auditing, or debugging Roblox combat or movement modules.
license: MIT
metadata:
  author: luau-movement-combat-skills
  version: "0.1.0"
---

# Luau Movement & Combat Auditor

Audit the provided Roblox Luau script or module in strict order. Read [references/luau-patterns.md](references/luau-patterns.md) when writing concrete Luau replacement snippets.

## Review Checklist

1. **Server authority and RemoteEvent validation**
   - Validate argument types (`typeof`) and reject `NaN` or infinite numbers before reading vector components.
   - Derive hitbox origins, facing direction, and cooldown timestamps on the server rather than trusting client-supplied positions, targets, or damage values.
   - Gate tag, knockback, and elimination credit behind server-tracked alive, stun, invulnerability, and round-active states.
2. **Movement, dash, and stun interrupts**
   - Verify dashes, wall-runs, knockback, and air combos cancel cleanly when stun, ragdoll, death, or round teleport begins.
   - Flag `LinearVelocity`, `VectorForce`, `AlignOrientation`, or `Attachment` instances that stay parented after an interrupt or timeout.
   - Check that `Humanoid.WalkSpeed`, `Humanoid.JumpPower` / `Humanoid.JumpHeight`, and `Humanoid.AutoRotate` are restored from a single state calculation instead of hardcoded numbers.
3. **Connection, thread, and instance cleanup**
   - Track `RBXScriptConnection` listeners, scheduled `task.delay` / `task.spawn` threads, active `Tween` instances, and temporary hitbox parts per character or per round.
   - Confirm cleanup runs on `CharacterRemoving`, `PlayerRemoving`, stun cancel, and round reset across FFA, team elimination, and objective defense modes.
4. **Severity and reporting format**
   - Group findings under `Critical`, `High`, and `Medium`.
   - For each finding, include:
     - **Location:** Function name or line reference.
     - **Failure mode:** How it breaks under latency, exploit input, or mid-action cancel.
     - **Fix:** A minimal, strict-typed (`--!strict`) Luau replacement snippet.
   - If the snippet is only a fragment and lacks surrounding state definitions, explicitly mark assumptions instead of inventing hidden globals.
