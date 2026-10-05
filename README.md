# SteamPunk Driver

A 2D delivery-driving game built in Unity and C#. Drive an ice-cream van around a stylized neighborhood, collect packages, deliver them to customers, and use temporary speed boosts to get around the map faster.

> **Learning project:** This game was created while learning Unity and C# and following a tutorial by **GMTK**. The tutorial provided the foundation for the project, while the repository documents my implementation and hands-on practice with Unity gameplay systems.

## Gameplay

- Control an ice-cream van from a top-down 2D perspective.
- Pick up an ice-cream package from a package pickup location.
- Deliver the package to a customer.
- Use boost items to temporarily increase the vehicle's speed.
- Navigate a neighborhood made from roads, houses, environmental props, and tile-based scenery.
- Avoid collisions, which return the vehicle to its regular speed.

## Controls

| Key | Action |
| --- | --- |
| `W` | Move forward |
| `S` | Move backward |
| `A` | Steer left |
| `D` | Steer right |

## Features Implemented

### Vehicle movement

- Keyboard-based driving controls using Unity's **Input System**.
- Forward and backward movement using frame-rate-independent movement with `Time.deltaTime`.
- Rotation-based steering for the vehicle.
- Configurable regular speed, boost speed, and steering speed through Unity's Inspector.

### Package delivery gameplay loop

- Package pickup detection using 2D trigger collisions.
- Delivery state tracking so the vehicle can carry one package at a time.
- Customer delivery detection and package completion handling.
- Temporary destruction of collected package objects after pickup.
- Customer removal after a successful delivery.
- Debug messages for pickup and delivery events.

### Speed boost system

- Boost pickup detection using tags and 2D triggers.
- Temporary speed increase when the player collects a boost item.
- On-screen boost status text using **TextMesh Pro**.
- Boost item removal after collection.
- Collision handling that restores the vehicle's regular speed and hides the boost indicator.

### Visual and scene systems

- A top-down 2D environment assembled with roads, houses, trees, rocks, fences, streetlights, and other props.
- Reusable Unity prefabs for boost items, customers, and package pickups.
- Particle-system feedback while carrying a package.
- Unity's **Universal Render Pipeline 2D** configuration.
- TextMesh Pro UI for gameplay feedback.
- Sprite-based artwork and tilemap-related Unity packages for building the environment.

## What I Learned

This project helped me practice and understand the following Unity and C# concepts:

### Unity fundamentals

- Creating and organizing a Unity project.
- Working with scenes, GameObjects, components, and the Inspector.
- Using serialized fields to expose gameplay settings for easy tuning.
- Creating and reusing prefabs.
- Applying tags to identify different gameplay objects.
- Using Unity's `Start()` and `Update()` lifecycle methods.
- Understanding `MonoBehaviour` scripts and component-based design.

### C# scripting

- Writing C# scripts that control Unity GameObjects.
- Declaring fields, variables, and boolean gameplay state.
- Using conditional logic to manage pickup, delivery, boost, and collision behavior.
- Calling Unity APIs such as `Translate`, `Rotate`, `Destroy`, `Debug.Log`, and particle-system methods.
- Referencing components and UI elements from scripts.
- Organizing gameplay logic into focused scripts for driving and delivery behavior.

### Physics and interaction

- Using `Collider2D` and `Collision2D` for 2D interactions.
- Responding to `OnTriggerEnter2D` for pickups and deliveries.
- Responding to `OnCollisionEnter2D` for vehicle collisions.
- Combining tags, triggers, and collision callbacks to create gameplay events.
- Using timers and delayed object destruction for gameplay feedback.

### Input and UI

- Reading keyboard input through Unity's Input System.
- Mapping input to movement and steering values.
- Updating UI visibility based on the current gameplay state.
- Displaying player feedback with TextMesh Pro.

### Game design and iteration

- Turning a simple delivery objective into a playable gameplay loop.
- Balancing regular movement, steering, and temporary speed boosts.
- Providing feedback through UI text, particles, object changes, and debug messages.
- Building a complete prototype by combining scripts, prefabs, physics, art assets, and scene setup.

## Technology Stack

- **Unity 6000.4.1f1**
- **C#**
- **Unity Input System**
- **Universal Render Pipeline 2D**
- **TextMesh Pro**
- **2D Physics**
- **Tilemap tools**
- **ShaderLab / HLSL** through Unity's rendering and TextMesh Pro assets

## Project Structure

```text
Assets/
├── Scenes/                 # Main Unity scene
├── script/                 # Gameplay scripts
│   ├── Driver.cs           # Vehicle movement, steering, and boost behavior
│   └── Delivery.cs         # Package pickup and customer delivery logic
├── Prefabs/                # Reusable gameplay objects
├── GameDev.tv - Delivery Dash Assets/
│   ├── Background Tiles/   # Environment tiles
│   ├── Houses/             # Building artwork
│   ├── Props & Stuff/      # Decorative environment props
│   ├── Road Pieces/        # Road artwork
│   └── Vehicle/            # Ice-cream van artwork
└── Settings/               # 2D and Universal Render Pipeline settings
```

## Getting Started

1. Install **Unity 6000.4.1f1** or a compatible Unity 6 editor version.
2. Clone this repository.
3. Open the project through Unity Hub.
4. Open `Assets/Scenes/SampleScene.unity`.
5. Press **Play** in the Unity Editor.
6. Use `W`, `A`, `S`, and `D` to drive and interact with packages, customers, and boost items.

## Project Status

This is a learning-focused prototype rather than a finished commercial game. It represents my first practical experience combining Unity scenes, C# scripts, 2D physics, prefabs, UI, particles, input handling, and environment assets into a playable project.

## Credits and Asset Attribution

- Gameplay development was completed as a learning exercise while following a tutorial by **GMTK**.
- The project includes delivery-game assets under `Assets/GameDev.tv - Delivery Dash Assets/`.
- Please review the included `GameDev.tv Asset License Agreement.txt` file for the applicable asset usage terms.

## License

No separate project license has been added yet. Refer to the included asset license agreement for the terms governing the bundled GameDev.tv assets.
