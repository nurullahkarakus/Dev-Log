[← Back](../README.md)

# Build Mode & Multiplayer Construction System

A grid-based building system inspired by Fortnite, written in C++ in Unreal Engine 5.

## 1. Grid-based Construction

<p><img src="../assets/build-mode/build-mode-1.gif" alt="Grid-based floor placement" width="240">&nbsp;<img src="../assets/build-mode/build-mode-5.gif" alt="Floor placement tests" width="240"></p>

I developed the building system with inspiration from Fortnite's construction mechanics, focusing on grid-based placement rather than freeform positioning.

Floor pieces are aligned to a structured grid, preventing unwanted overlaps and inconsistent placement. I apply the same placement rules across different construction elements to maintain a consistent building system.

I developed the system entirely in C++ using Unreal Engine 5.

## 2. Ghost Previews & Placement

<p><img src="../assets/build-mode/build-mode-2.gif" alt="Wall placement with ghost preview" width="240">&nbsp;<img src="../assets/build-mode/build-mode-3.gif" alt="Stairs and upper floor" width="240">&nbsp;<img src="../assets/build-mode/build-mode-6.gif" alt="Stair placement tests" width="240"></p>

Every construction piece has a ghost preview that appears before placement, allowing players to see where the structure will be built.

Pressing the left mouse button confirms the placement, removes the preview and spawns the actual construction piece.

I implemented a dedicated input to activate Build Mode, switching the character into construction mode.

The system supports multiple construction types:

- Floors
- Walls
- Stairs
- Roofs

Upper-floor construction uses a separate material and building piece, following the same general approach as Fortnite's building system.

## 3. Material Variations

![Construction materials](../assets/build-mode/build-mode-4.gif)

I implemented three distinct construction materials:

- **Wood**
- **Brick**
- **Metal**

Each material has its own visual appearance and construction properties. Different materials can be used side by side within the same structure.

Each construction piece also has its own health and damage behavior. I documented the damage system separately in the [Damage System](./damage.md) Dev-Log.

## 4. Multiplayer Construction

I designed the building system to support multiplayer gameplay.

Construction placement and building interactions are designed to work across networked players, allowing multiple players to build within the same environment.

I developed the system without relying on third-party building plugins.

## 5. C++ Architecture & Implementation

I implemented the underlying gameplay logic, data handling and system functionality in C++.

I do not use Blueprints for gameplay logic or system implementation. I use widgets and materials for visual presentation, while handling their underlying functionality, data and interactions through C++.

This keeps the building system's logic centralized in C++ while allowing visual elements to be designed independently.

## 6. Runtime Avatar Integration

Players enter the game using their selected Ready Player Me avatars from the avatar management system I developed.

Since these avatars are not bundled directly into the game, I use dedicated manager systems to handle their distribution and runtime presentation across connected players.

Other players can see each other's selected characters in real time without requiring every avatar to be permanently embedded in the game or repeatedly downloaded by each player.

This approach connects my avatar management system with the multiplayer gameplay environment while keeping character assets separate from the game client.
