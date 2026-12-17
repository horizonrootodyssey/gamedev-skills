---
name: pixel-asset-pipeline
description: Standards for pixel art game assets, including tile sizes, limited palettes, spritesheet grids, atlas JSON, file naming, and frame consistency checks.
tags: pixel-art, assets, pipeline, spritesheet
---

# Pixel Asset Pipeline

## Base tile size
Pick one base tile size, for example 16x16 or 32x32, and stick to it. Every asset should snap to this grid. Do not mix tile sizes in one project unless you have a clear reason.

## Palette and light
Use a limited palette. Define it once and reuse it across assets. Keep one consistent light direction so sprites and tiles look like they belong together.

## Spritesheet and atlas
Draw animations on a spritesheet in a uniform grid with equal rows and columns. Generate a JSON atlas with frames. Each frame needs x, y, w, h and a duration in milliseconds.

Example atlas snippet for a 4-frame horizontal idle strip:

{
  "frames": [
    {"x": 0, "y": 0, "w": 16, "h": 16, "duration": 120},
    {"x": 16, "y": 0, "w": 16, "h": 16, "duration": 120}
  ],
  "meta": {"image": "char_hero_idle_4f.png", "tile_w": 16, "tile_h": 16}
}

## Naming
Use lowercase with underscores: char_hero_idle_4f.png. Include the subject, action, and frame count. Do not use spaces or capital letters.

## Animation rules
Set frame counts per action. Idle loops, run loops, attack plays once. Decide which animations loop and which do not before you draw.

## Checks
Check transparency. Remove stray pixels. Keep a consistent baseline and frame alignment so characters do not bounce when they animate.

## Tips
Work at 100 percent zoom so pixels stay crisp. Export sprites as PNG. Keep a reference palette file in art/ so every asset uses the same colors.

## Folders
Keep source sheets and generated atlases in separate folders. Example: art/source/ and art/atlas/. Never edit the generated atlas by hand.
