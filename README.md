# luau-movement-combat-skills

Modular Agent Skills for ChatGPT, OpenAI Codex, and compatible coding agents that audit Roblox Luau gameplay scripts and guide asset creation from Blender into Roblox Studio.

## Included Skills

- `skills/luau-movement-combat-auditor/`: Reviews `RemoteEvent` validation, hitboxes, dashes, stuns, cooldowns, and round-state cleanup, backed by strict-typed (`--!strict`) Luau fix snippets inside `references/luau-patterns.md`.
- `skills/roblox-anime-animation-director/`: Enforces three-phase combat timing (anticipation, strike with hit-stop, follow-through), parkour banking angles, and `Enum.AnimationPriority` tiers.
- `skills/roblox-highcraft-model-director/`: Guides multi-part beveled silhouettes, crisp panel lines, accurate joint pivots, and `VFX_Socket_*` naming.
- `skills/roblox-anime-vfx-director/`: Directs four-stage anime VFX layering, high-contrast value ramps, custom slash/shockwave meshes, trails, beams, and collision-free cleanup.
- `skills/roblox-blender-pipeline-director/`: Routes models, animations, and custom VFX meshes/flipbooks into Blender by default (or any tool the owner picks) and coordinates every companion skill for Roblox Studio export.

## Install

Clone the repository and copy the skill folders into `~/.agents/skills/` (Codex also scans `~/.codex/skills/`, or use `.agents/skills/` inside a single project):

```bash
git clone https://github.com
mkdir -p ~/.agents/skills
cp -r luau-movement-combat-skills/skills/* ~/.agents/skills/
```

Restart Codex if a newly copied skill does not show up right away.

## Usage

Invoke any skill in Codex with `$` followed by the folder name (for example, `$luau-movement-combat-auditor` or `$roblox-blender-pipeline-director`), or run `/skills` to list installed skills.

## License

Released under the MIT License.
