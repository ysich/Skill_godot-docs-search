---
name: godot-docs-search
description: Search and apply the local Godot documentation in this project before using the web. Use when answering Godot engine questions, checking API behavior, looking up node or class usage, verifying C# or GDScript patterns, or making architecture decisions for this 2D RPG project.
---

# Godot Docs Search

Use this skill whenever the task depends on Godot knowledge that should be verified from the local docs first.

This skill bundles a local copy of the official Godot docs under `references/godot-docs/`. Treat it as the primary source of truth before using web search.

If the current project also has its own `godot-docs/` directory, you may use it as a quick local mirror, but the bundled `references/godot-docs/` copy is the portability baseline for this skill.

## Required Search Order

Follow this order strictly:

1. Search `godot-docs/` for the concept or feature.
2. Search `references/godot-docs/classes/` for API and node class details.
3. Search `references/godot-docs/tutorials/` for workflow and best practices.
4. Use the web only if the local docs do not answer the question.

If local docs are enough, do not browse.

## Search Workflow

Prefer `rg` for fast lookup. If `rg` is unavailable, use PowerShell `Select-String`.

Run search commands from the skill folder when possible so relative paths resolve cleanly.

### Concept Search

Use this when the user asks about a system, pattern, or engine feature:

```powershell
rg -n "signal|autoload|resource|scene tree" references/godot-docs/getting_started references/godot-docs/tutorials -g "*.rst"
```

Fallback:

```powershell
Get-ChildItem references/godot-docs/getting_started, references/godot-docs/tutorials -Recurse -Filter *.rst |
  Select-String -Pattern "signal|autoload|resource|scene tree"
```

### Class Search

Use this when the user asks about a specific node, resource, or API type:

```powershell
rg -n "CharacterBody2D|TileMap|NavigationAgent2D|AnimationTree" references/godot-docs/classes -g "*.rst"
```

Fallback:

```powershell
Get-ChildItem references/godot-docs/classes -Recurse -Filter *.rst |
  Select-String -Pattern "CharacterBody2D|TileMap|NavigationAgent2D|AnimationTree"
```

### Tutorial Search

Use this when the user needs implementation guidance rather than raw API details:

```powershell
rg -n "save|inventory|navigation|input|state machine" references/godot-docs/tutorials -g "*.rst"
```

## How To Read Results

- Use `classes/` for inheritance, properties, methods, signals, and caveats.
- Use `tutorials/` for setup sequence, recommended workflow, and architectural guidance.
- Use `getting_started/` when the user needs fundamentals or when the task touches scenes, nodes, signals, resources, or scripting basics.
- When both class docs and tutorials exist, combine them: use tutorial guidance for the approach, then confirm exact API usage in class docs.

## 2D RPG Priority Topics

For this project, check these areas first when relevant:

- Movement and collision: `CharacterBody2D`, `CollisionShape2D`, `Area2D`
- World building: `TileMap`, tilesets, layers
- Interaction: signals, input actions, scene instances, groups
- Combat and triggers: `Area2D`, timers, animation playback, hit detection
- UI: `Control`, containers, anchors, theme usage
- Data and persistence: `Resource`, file IO, save/load
- AI and pathfinding: `NavigationAgent2D`, navigation tutorials
- Animation: `AnimationPlayer`, `AnimationTree`, sprite playback
- Global systems: autoload singletons

## Answering Rules

- Base the answer on the local docs when possible.
- Mention the exact doc file(s) you used when the answer depends on a specific API behavior or workflow.
- If the local docs are incomplete, say that explicitly before using the web.
- Prefer Godot-native 2D RPG patterns over generic engine-agnostic advice.
- Keep explanations practical and implementation-oriented for this project.
- When citing bundled docs, prefer `references/godot-docs/...` paths so the citation remains valid after migration.

## Useful Starting Points

- `references/godot-docs/classes/class_characterbody2d.rst`
- `references/godot-docs/classes/class_tilemap.rst`
- `references/godot-docs/classes/class_navigationagent2d.rst`
- `references/godot-docs/classes/class_animationtree.rst`
- `references/godot-docs/tutorials/physics/using_character_body_2d.rst`
- `references/godot-docs/tutorials/navigation/navigation_introduction_2d.rst`
- `references/godot-docs/tutorials/scripting/resources.rst`
- `references/godot-docs/tutorials/scripting/singletons_autoload.rst`
- `references/godot-docs/tutorials/ui/index.rst`

## Practical Default

When a Godot question arrives, do this:

1. Identify whether it is a concept question, class question, or workflow question.
2. Search the matching local docs folder first.
3. Open the most relevant `.rst` files and extract only the details needed for the task.
4. Apply the result in a Godot-friendly way for a 2D RPG project.

## Portability

This skill is intended to be copied as a standalone folder.

- Keep `SKILL.md` together with `references/godot-docs/`.
- Do not assume the destination repo has a root-level `godot-docs/` folder.
- If storage matters, you may prune images later, but keep all `.rst` files for searchability.
