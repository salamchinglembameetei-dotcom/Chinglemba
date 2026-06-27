# Gangster Paradise - Development Guide

## Quick Start

1. **Install Godot 4.1+** from https://godotengine.org/
2. **Clone and open** the project in Godot
3. **Press F5** to run the game

## Project Structure

```
Chinglemba/
├── scripts/
│   ├── game_manager.gd
│   ├── player/
│   ├── ui/
│   ├── missions/
│   ├── world/
│   └── ai/
├── scenes/
│   ├── main.tscn
│   ├── player/
│   ├── ui/
│   ├── missions/
│   └── world/
├── assets/
│   ├── models/
│   ├── textures/
│   └── sounds/
└── resources/
```

## Core Systems

### GameManager
Central hub managing:
- Game state
- Player progression
- System signals

### Player System
- Movement & animations
- Combat & weapons
- Health & status
- Vehicle interaction

### Mission System
- Mission tracking
- Objectives
- Rewards

### AI System
- NPC behavior
- Pathfinding
- Combat

### UI System
- HUD display
- Menus
- Notifications

## Common Tasks

### Add New Mission
```gdscript
var mission = Mission.new()
mission.id = "mission_01"
mission.name = "First Mission"
mission.objectives = ["Objective 1"]
mission.reward_money = 5000
```

### Add NPC
1. Create scene in `scenes/world/npc/`
2. Attach `npc.gd` script
3. Configure properties

### Build for Android
1. Export → Android
2. Configure package name
3. Export APK

## Performance Tips

- Use texture compression (ETC2/ASTC)
- Bake lighting
- Optimize NPC update frequency
- Use object pooling
- Monitor FPS with Profiler

## Resources

- Godot Docs: https://docs.godotengine.org/
- GDScript: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/
- Asset Store: https://godotengine.org/asset-library/