# luau-movement-combat-skills

Reusable Agent Skills for ChatGPT, OpenAI Codex, and compatible coding agents that audit Roblox Luau movement, hitbox, cooldown, and round-state scripts.

## Repository Layout

- `skills/luau-movement-combat-auditor/SKILL.md`: Main audit workflow and output format.
- `skills/luau-movement-combat-auditor/references/luau-patterns.md`: Concrete server-side Luau fix patterns loaded only when needed.

## Install

Copy the skill folder into your personal Agent Skills directory (Codex scans `~/.agents/skills/` as well as `~/.codex/skills/`):

```bash
mkdir -p ~/.agents/skills
cp -r skills/luau-movement-combat-auditor ~/.agents/skills/
```

For a single repository instead of your whole machine, copy it into `.agents/skills/` at the root of your project. Restart Codex if the skill does not appear immediately.

## Usage

Invoke the skill in Codex with `$luau-movement-combat-auditor` (or list installed skills with `/skills`), or let the agent load it automatically when you ask it to review a Luau combat or movement module.

Example prompt:

> `$luau-movement-combat-auditor` Audit this server dash and hitbox script for client trust bugs, stuck constraints, and cleanup leaks when a player gets stunned mid-dash.

## License

MIT
