[← Back](../README.md)

# Building Damage & Destruction System

Material-based building health and Chaos destruction, built on top of the Build Mode system.

## 1. Material-based Damage

![Wood, brick and metal walls](../assets/damage/damage-1.gif)

I developed a building damage system with different damage values for each construction material.

Players can switch to a pickaxe using the Build Mode toggle input and attack placed construction pieces, following a familiar Fortnite-inspired interaction.

Each pickaxe hit applies a different amount of damage depending on the wall material:

| Material | Damage per hit |
|---|---:|
| Wood | 25 |
| Brick | 15 |
| Metal | 5 |

This gives each material a different level of resistance and changes how many hits are required to destroy it.

## 2. Damage Feedback

<p><img src="../assets/damage/damage-2.gif" alt="Wood wall damage" width="240">&nbsp;<img src="../assets/damage/damage-3.gif" alt="Brick wall damage" width="240">&nbsp;<img src="../assets/damage/damage-4.gif" alt="Metal wall damage" width="240"></p>

When a player hits a construction piece, I display the damage value at the impact location.

A health progress bar above the structure also shows its remaining durability, giving immediate visual feedback after each hit.

## 3. Destruction System

When a construction piece reaches zero health, I trigger its destruction using Unreal Engine's Chaos Destruction system.

The structure breaks apart instead of simply disappearing, providing physical destruction feedback during gameplay.

## 4. Multiplayer Implementation

I designed and implemented the damage and destruction mechanics to work in the online multiplayer environment.

The system connects construction health, damage feedback and destruction behavior with the multiplayer building system, allowing players to interact with destructible structures during a shared gameplay session.

## 5. C++ Implementation

I implemented the underlying damage calculations, material-specific behavior and gameplay logic in C++ using Unreal Engine.

The system builds on the construction framework documented in [Build Mode & Multiplayer Construction System](./build-mode.md).
