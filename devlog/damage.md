[← Back](../README.md)

# Building Damage & Destruction System

<table>
  <tr>
    <td width="50%">
      <img src="../assets/damage/damage-1.gif" alt="Placement of wood, brick and metal walls" width="100%">
      <p align="center"><sub>Wall placement with different materials</sub></p>
    </td>
    <td width="50%">
      <img src="../assets/damage/damage-2.gif" alt="Pickaxe damage applied to a wooden wall" width="100%">
      <p align="center"><sub>Wood wall damage and destruction</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="../assets/damage/damage-3.gif" alt="Pickaxe damage applied to a brick wall" width="100%">
      <p align="center"><sub>Brick wall damage and destruction</sub></p>
    </td>
    <td width="50%">
      <img src="../assets/damage/damage-4.gif" alt="Pickaxe damage applied to a metal wall" width="100%">
      <p align="center"><sub>Metal wall damage and destruction</sub></p>
    </td>
  </tr>
</table>

## Material-based damage

I developed a building damage system with different damage values for each construction material.

Players can switch to a pickaxe using the Build Mode toggle input and attack placed construction pieces, following a familiar Fortnite-inspired interaction.

Each pickaxe hit applies a different amount of damage depending on the wall material:

| Material | Damage per hit |
|---|---:|
| Wood | 25 |
| Brick | 15 |
| Metal | 5 |

This gives each material a different level of resistance and changes how many hits are required to destroy it.

## Damage feedback

When a player hits a construction piece, I display the damage value at the impact location.

A health progress bar above the structure also shows its remaining durability, giving immediate visual feedback after each hit.

## Destruction system

When a construction piece reaches zero health, I trigger its destruction using Unreal Engine's Chaos Destruction system.

The structure breaks apart instead of simply disappearing, providing physical destruction feedback during gameplay.

## Multiplayer implementation

I designed and implemented the damage and destruction mechanics to work in the online multiplayer environment.

The system connects construction health, damage feedback and destruction behavior with the multiplayer building system, allowing players to interact with destructible structures during a shared gameplay session.

## C++ implementation

I implemented the underlying damage calculations, material-specific behavior and gameplay logic in C++ using Unreal Engine.

The system builds on the construction framework documented in [Build Mode & Multiplayer Construction System](./build-mode.md).
