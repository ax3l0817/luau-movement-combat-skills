luau-movement-combat-skills

A set of reusable instruction packs (Agent Skills) for ChatGPT, OpenAI Codex, and other AI coding assistants. They help Roblox developers catch gameplay bugs in Luau scripts and guide AI tools when building 3D models, anime-style fight animations, parkour movement, and visual effects from Blender into Roblox Studio.
Each pack tells the AI to follow every rule you give it—proportions, timing, colors, chosen software, and cleanup—instead of skipping steps or giving generic results.

Included Skills


1. luau-movement-combat-auditor

• Path: skills/luau-movement-combat-auditor/SKILL.md
• Focus: Reviewing Roblox gameplay scripts for fast movement, tag, dashes, hitboxes, stuns, cooldowns, and round resets.
• How it helps: Finds places where exploiters could fake hits or cooldowns by sending bad data to the server, catches leftover physics forces that leave players stuck after a stun or teleport, and makes sure old timers and event listeners get deleted when a player leaves or a round restarts.
• Extra examples: Comes with references/luau-patterns.md, which includes ready-to-use strict Luau (--!strict) examples for checking incoming numbers and safely cancelling dashes.

2. roblox-anime-animation-director

• Path: skills/roblox-anime-animation-director/SKILL.md
• Focus: Anime-inspired fight animations and smooth parkour movement for R6, R15, and custom characters.
• How it helps: Breaks every attack into a clear wind-up, a fast strike with a short impact freeze (hit-stop), and a natural follow-through. It also guides leaning on wall-runs, slides, vaults, and air dashes, and stops old animations cleanly when a character gets stunned or knocked out.

3. roblox-highcraft-model-director

• Path: skills/roblox-highcraft-model-director/SKILL.md
• Focus: Detailed blocky 3D models with sharp panel lines and slightly rounded edges in Blender or Roblox Studio.
• How it helps: Keeps the AI from handing back plain cubes by building models in layers (main shape, armor or trim plates, and small details like vents and bolts). It also sets clean hinge points for moving parts and uses clear names (Primary_, Trim_, Joint_, Emissive_, VFX_Socket_) so effects attach in the right spots.

4. roblox-anime-vfx-director

• Path: skills/roblox-anime-vfx-director/SKILL.md
• Focus: High-impact anime fight effects in Roblox Studio that stay smooth during live matches.
• How it helps: Builds each move in four steps—charge-up, impact flash with camera shake, main burst (curved slash meshes, glowing trails, beams, and sparks), and fade-out marks on the ground—while turning off collisions on effect parts and cleaning them up afterward so matches do not lag.

5. roblox-blender-pipeline-director

• Path: skills/roblox-blender-pipeline-director/SKILL.md
• Focus: Choosing the right app for each asset and moving finished work from Blender into Roblox Studio.
• How it helps: Uses whatever app you ask for first, and defaults to building models, animations, custom effect shapes, and sprite sheets inside Blender while applying the other four packs automatically. It ends with clean .fbx export settings and a checklist for hooking everything up in Roblox Studio.

Install

Download the repository and copy the folders inside skills/ into your personal skills folder (Codex checks ~/.agents/skills/ as well as ~/.codex/skills/):
bash
git clone https://github.com/ax3l0817/luau-movement-combat-skills.git
mkdir -p ~/.agents/skills
cp -r luau-movement-combat-skills/skills/* ~/.agents/skills/
Use code with caution.
If you only want these skills inside one project instead of your whole computer, copy them into .agents/skills/ at the top folder of that project:
bash
mkdir -p .agents/skills
cp -r luau-movement-combat-skills/skills/* .agents/skills/
Use code with caution.
Restart Codex if a newly copied skill does not appear right away.

Usage

Type /skills in Codex to make sure they loaded, then call any pack by typing $ before its folder name:
• $luau-movement-combat-auditor Audit this server dash and hitbox script for client trust bugs, stuck constraints, and cleanup leaks when a player gets stunned mid-dash.
• $roblox-anime-animation-director Design a three-hit sword combo and left/right wall-run transition set for an R15 rig with hit-stop pose markers.
• $roblox-highcraft-model-director Spec a multi-part beveled greatsword with recessed seams, an emissive core, and named VFX_Socket_ attachments.
• $roblox-anime-vfx-director Build a four-stage crescent slash effect with a white-hot core, dark ink outline, camera punch, and pooled client cleanup.
• $roblox-blender-pipeline-director Build a boss weapon, finisher animation, and twisted shockwave mesh in Blender and output the Roblox Studio export checklist.

Releases

• v0.1.0: First release with luau-movement-combat-auditor and references/luau-patterns.md.
• v0.4.0: Added roblox-anime-animation-director, roblox-highcraft-model-director, roblox-anime-vfx-director, and roblox-blender-pipeline-director.

License

Released under the MIT License. See LICENSE for full terms.
