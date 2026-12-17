[← Back](../README.md)

# Achievement System & Live Progression

<table>
  <tr>
    <td width="33%">
      <img src="../assets/achievement/achievement-1.gif" alt="Live achievement configuration update" width="100%">
    </td>
    <td width="33%">
      <img src="../assets/achievement/achievement-2.gif" alt="Achievement progression during gameplay" width="100%">
    </td>
    <td width="33%">
      <img src="../assets/achievement/achievement-3.gif" alt="Completed achievements in the achievement menu" width="100%">
    </td>
  </tr>
</table>

## Live achievement updates

Achievement definitions and progression requirements are managed through a custom-built C#/.NET ASP.NET Core Web API rather than being hardcoded into the game.

Using Swagger, I can interact directly with the API endpoints to retrieve, create and update achievement data through HTTP requests such as GET, POST and PUT.

For example, an achievement requiring 25 punches can be updated to require 50 through the API. The change is reflected in the game immediately, without modifying the game client or rebuilding the application.

New achievements can also be added through the API and become available in-game while the game is running.

## Hierarchical achievement structure

The system supports multiple achievement categories, each containing its own subcategories and individual achievements.

Achievements can have multiple progression tiers, each with its own requirements. For example:

- **1 Star:** 25 punches
- **2 Stars:** 50 punches
- **3 Stars:** Further progression milestones

Achievement requirements, tier definitions, images, descriptions and display text are retrieved from the database through the API.

## Gameplay integration

Achievements track player actions during gameplay. Actions such as punching and kicking contribute to the corresponding achievement progress.

Whenever an achievement receives progress, a notification appears on the left side of the screen, providing immediate visual feedback.

The loading screen also includes character interactions, allowing achievement progress to be demonstrated through actions such as punching and kicking.

## Completion tracking

Completed achievements are marked accordingly in the achievement menu. Players can review their progress and distinguish completed achievements from those still in progress.

## Backend & data management

The entire achievement system is powered by a custom-built C#/.NET backend and a MySQL database.

- **Database-driven content:** Achievement definitions, categories, subcategories, progression tiers, images and text are retrieved through the API.
- **User-specific data:** Each player's achievement progress and completion status are stored separately in the database.
- **Dynamic configuration:** Achievement requirements and new entries can be changed without hardcoding them into the game.
- **Centralized management:** Achievement definitions and player progression are handled through the backend.

This approach keeps achievement content and player data independent of the game client, allowing the system to evolve without requiring a new game build for every content update.
