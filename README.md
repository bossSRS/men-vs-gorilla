# 🦍 Men vs Gorilla

**Men vs Gorilla** is an action-packed 3D combat and survival game where players take part in high-stakes encounters between human combatants and a formidable gorilla. Built with dynamic combat mechanics, AI behaviors, and responsive controls, the game delivers intense arena battles and survival gameplay.

---

## 🌟 Key Features

- **Dynamic Combat Mechanics**: Melee attacks, combos, heavy strikes, dodges, and blocking systems.
- **Intelligent Enemy AI**: Responsive behaviors including patrol routines, aggro states, dynamic chasing, leap attacks, and enraged state triggers.
- **Health & Stamina Systems**: Strategic resource management for stamina-based attacks, sprinting, and health recovery.
- **Ragdoll & Hit Reactions**: Impact physics, directional knockbacks, and ragdoll transitions upon defeat.
- **Visual & Audio FX**: Particle effects for strikes, weapon swings, dust trails, roar shockwaves, and spatial combat audio.
- **Modular Codebase**: Engineered using clean C# architecture following SOLID principles and DRY patterns for easy scalability.

---

## 🛠️ Tech Stack & Dependencies

- **Engine**: Unity Engine (Universal Render Pipeline - URP recommended)
- **Language**: C# (.NET / Mono)
- **Physics**: Unity 3D Rigidbody, Raycast hitboxes, and Character Controller
- **Animation**: Mecanim State Machine with blend trees and animation events
- **Navigation**: Unity NavMesh for intelligent pathfinding and chasing

---

## 📂 Project Structure

```text
MenVsGorilla/
├── Assets/
│   ├── Animations/         # Attack combos, idle, run, hit reactions, and roar clips
│   ├── Audio/              # Combat impacts, roars, ambient arena sounds, and music
│   ├── Materials/          # PBR materials, fur textures, and arena surfaces
│   ├── Models/             # 3D character meshes, gorilla models, and environment props
│   ├── Prefabs/            # Pre-configured fighters, AI agents, FX, and UI overlays
│   ├── Scenes/             # Combat arena, main menu, and test grounds
│   ├── Scripts/            # Core C# source code
│   │   ├── AI/             # Gorilla state machine, sensory perception, and attacks
│   │   ├── Combat/         # Hitbox detection, damage calculations, and combo systems
│   │   ├── Core/           # Game flow, match rounds, and win/loss conditions
│   │   ├── Player/         # Input handling, movement, dodging, and attack triggers
│   │   └── UI/             # Health bars, stamina gauges, victory screens, and HUD
│   └── VFX/                # Impact sparks, dust clouds, and visual hit markers
└── ProjectSettings/        # Input manager settings, tags, and physics matrix
