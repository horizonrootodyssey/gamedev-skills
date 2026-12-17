---
name: godot-4
description: Practical Godot 4.x workflow for AI agents, covering project layout, scenes vs scripts, clean GDScript, input, animation, and build and test rules.
tags: godot, gdscript, game-dev, engine
---

# Godot 4.x Workflow

## Project layout
Keep folders tidy: scenes/, scripts/, art/, audio/, tests/. Put each scene in scenes/ and its script in scripts/. Match names so a script is easy to find.

## Scenes and scripts
Prefer small scenes composed with instances. Attach scripts to scene roots. Give nodes clear names. Use signals for cross-node communication instead of long node paths like get_node("../../Player").

## GDScript
Write typed GDScript. Use explicit types for variables and return values. Keep scripts short. Avoid huge files.

## Pixel characters
Use CharacterBody2D with move_and_slide() for pixel characters. Set texture filter to nearest for pixel art: CanvasItem.texture_filter = 2, or set the project setting. This keeps pixels sharp.

## Input
Handle input through InputMap actions. Map jump, move_left, move_right in the project settings and read them in code with Input.is_action_pressed("ui_accept") or similar.

## Animation
Use AnimationPlayer or AnimatedSprite2D with SpriteFrames for 2D animation.

## Testable logic
Keep game logic testable outside the editor when possible. Separate pure functions from node code so they can be checked without Godot.

## Done check
Before claiming done, check for parse errors. Run Godot headless if available: godot --headless --path . --quit, or open and run a scene. Report honestly if Godot cannot run in your environment.

## Phone development
This project is developed on a phone with Godot 4.x. Keep scenes and scripts small. Avoid huge files and complex node trees so the editor stays responsive.
