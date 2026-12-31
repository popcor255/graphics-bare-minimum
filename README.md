# Graphics bare minimum

A skill for AI coding agents that checks a 3D game in two parts and reports what is missing.

**Part 1, the 13 basic graphics points:** soft shadows, sky light, tone mapping, ambient occlusion, bounced light, fog, foliage, grass, instancing, practical lights, field of view, post-processing and PBR materials.

**Part 2, the finished look:** one art style, matching size and detail, finished places, no visible repeats or edges, readable action, movement and feedback, screen UI, and frame rate.

Each part gets its own result, because a game can have every graphics feature and still not look professionally made.

It is written for three.js, but the same results can be checked in any engine. It only checks; it does not change the game unless you ask for fixes.

## Install

Put `SKILL.md` in a folder named `graphics-bare-minimum` inside your agent's skills folder:

| Agent | For all your projects | For one project |
|---|---|---|
| Claude Code | `~/.claude/skills/graphics-bare-minimum/SKILL.md` | `.claude/skills/graphics-bare-minimum/SKILL.md` |
| OpenCode | `~/.config/opencode/skills/graphics-bare-minimum/SKILL.md` | `.opencode/skills/graphics-bare-minimum/SKILL.md` |

Use a model that can view images. A text-only model can still check the code, but it must report everything that needs a picture as "not seen".

## Use

Ask something like "does my game have the graphics basics?" or "why does my game look cheap?", or in Claude Code type `/graphics-bare-minimum`.

## Credit

Points 1 to 12 come from Coding Quests, [How to make Godot 3D look better](https://codingquests.io/blog/how-to-make-godot-3d-look-better). Point 13, PBR materials with an environment map, and Part 2, the finished look, were added here.
