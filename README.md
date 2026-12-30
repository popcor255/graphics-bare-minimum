# Graphics bare minimum

A skill for AI coding agents that checks a 3D game against 13 basic graphics points and reports what is missing: soft shadows, sky light, tone mapping, ambient occlusion, bounced light, fog, foliage, grass, instancing, practical lights, field of view, post-processing and PBR materials.

It is written for three.js, but the same 13 results can be checked in any engine. It only checks; it does not change the game unless you ask for fixes.

## Install

For Claude Code, put `SKILL.md` in a folder named `graphics-bare-minimum` inside your skills folder:

- For all your projects: `~/.claude/skills/graphics-bare-minimum/SKILL.md`
- For one project: `.claude/skills/graphics-bare-minimum/SKILL.md`

## Use

Ask something like "does my game have the graphics basics?" or "why does my game look flat?", or type `/graphics-bare-minimum`.

## Credit

Points 1 to 12 come from Coding Quests, [How to make Godot 3D look better](https://codingquests.io/blog/how-to-make-godot-3d-look-better). Point 13, PBR materials with an environment map, was added here.
