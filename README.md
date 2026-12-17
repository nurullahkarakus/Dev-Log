# Unreal Engine 5 — Gameplay Systems Portfolio

<img src="assets/banner.png" alt="Unreal Engine 5 Gameplay Systems Portfolio" width="100%">

An independent Unreal Engine 5 project focused on gameplay systems, multiplayer architecture, and backend integration. This repository documents the systems I have developed, with visual demonstrations and technical breakdowns of their implementation.

> **Portfolio Project — Not a Released Game**
>
> This project was developed for portfolio and technical demonstration purposes. It is not a released commercial game. Some gameplay and UI elements are inspired by existing games, but all showcased systems and implementations are independently developed. This project is not affiliated with, endorsed by, or sponsored by Epic Games.

## Systems

<table>   <tr>     <td width="33%" valign="top">       <a href="devlog/login.md">         <img src="assets/login/eos-login.gif" width="100%" alt="Authentication and Login">       </a>       <h3>01. Authentication & Login</h3>       EOS authentication, account registration, login, password recovery, and player data integration through a custom backend.       <br><br>       <a href="devlog/login.md">View Devlog →</a>     </td>     <td width="33%" valign="top">       <a href="devlog/account-menu.md">         <img src="assets/account-menu/account-menu-1.gif" width="100%" alt="Account Menu">       </a>       <h3>02. Account Menu</h3>       Account management and Ready Player Me character integration, including locally cached avatar models.       <br><br>       <a href="devlog/account-menu.md">View Devlog →</a>     </td>     <td width="33%" valign="top">       <a href="devlog/user.md">         <img src="assets/user/user-2.gif" width="100%" alt="User Profiles">       </a>       <h3>03. User Profiles</h3>       Player lookup, dynamic avatar expressions and poses, profile images, and individual wallet data.       <br><br>       <a href="devlog/user.md">View Devlog →</a>     </td>   </tr>   <tr>     <td width="33%" valign="top">       <a href="devlog/friend.md">         <img src="assets/friend/friend-1.gif" width="100%" alt="Friend System">       </a>       <h3>04. Friend System</h3>       Player search, friend requests, relationship management, friendship scores, and social interactions.       <br><br>       <a href="devlog/friend.md">View Devlog →</a>     </td>     <td width="33%" valign="top">       <a href="devlog/message.md">         <img src="assets/message/message-1.gif" width="100%" alt="Messaging System">       </a>       <h3>05. Messaging System</h3>       Real-time messaging, persistent chat history, offline message support, gift notifications, and game announcements.       <br><br>       <a href="devlog/message.md">View Devlog →</a>     </td>     <td width="33%" valign="top">       <a href="devlog/lobby.md">         <img src="assets/lobby/lobby-1.gif" width="100%" alt="Multiplayer Lobby">       </a>       <h3>06. Multiplayer Lobby</h3>       EOS session management, independent lobbies, player invitations, party synchronization, and match transitions.       <br><br>       <a href="devlog/lobby.md">View Devlog →</a>     </td>   </tr>   <tr>     <td width="33%" valign="top">       <a href="devlog/build-mode.md">         <img src="assets/build-mode/build-mode-1.gif" width="100%" alt="Build Mode">       </a>       <h3>07. Build Mode</h3>       Grid-based construction with floors, walls, stairs, and roofs, designed for multiplayer gameplay.       <br><br>       <a href="devlog/build-mode.md">View Devlog →</a>     </td>     <td width="33%" valign="top">       <a href="devlog/damage.md">         <img src="assets/damage/damage-1.gif" width="100%" alt="Building Damage System">       </a>       <h3>08. Damage & Destruction</h3>       Material-based building health, weapon damage values, and destruction effects using Unreal Engine Chaos.       <br><br>       <a href="devlog/damage.md">View Devlog →</a>     </td>     <td width="33%" valign="top">       <a href="devlog/avatars.md">         <img src="assets/avatars/avatars-1.gif" width="100%" alt="Avatar Management">       </a>       <h3>09. Avatar Management</h3>       Ready Player Me avatar selection, local GLB caching, runtime integration, and character animation controls.       <br><br>       <a href="devlog/avatars.md">View Devlog →</a>     </td>   </tr>   <tr>     <td width="33%" valign="top">       <a href="devlog/achievement.md">         <img src="assets/achievement/achievement-1.gif" width="100%" alt="Achievement System">       </a>       <h3>10. Achievement System</h3>       Backend-driven achievements, configurable progression tiers, and live updates without rebuilding the game.       <br><br>       <a href="devlog/achievement.md">View Devlog →</a>     </td>     <td width="33%" valign="top">       <a href="devlog/components.md">         <img src="assets/components/compass-system.gif" width="100%" alt="Gameplay HUD and Compass">       </a>       <h3>11. HUD & Compass</h3>       Gameplay HUD layout and a compass system integrated into the Unreal Engine interface.       <br><br>       <a href="devlog/components.md">View Devlog →</a>     </td>     <td width="33%" valign="top">       <a href="devlog/localization.md">         <img src="assets/localization/localization-1.gif" width="100%" alt="Localization System">       </a>       <h3>12. Localization</h3>       Multilingual interface support and localized gameplay UI, including lobby interactions.       <br><br>       <a href="devlog/localization.md">View Devlog →</a>     </td>   </tr> </table>

## Technical Overview

**Game Development:** Unreal Engine 5, C++  
**Backend:** C#/.NET, ASP.NET Core Web API, MySQL, REST APIs  
**Multiplayer:** Epic Online Services (EOS), custom session and social systems  
**Avatar Integration:** Ready Player Me, GLB  
**Destruction:** Unreal Engine Chaos  
**Tools:** Visual Studio, Git, Blender, Swagger

## Development Approach

- Gameplay systems and core logic are written in C++, including UI logic. Blueprints are limited to visual assets.
- Backend-driven features use custom REST APIs and MySQL.
- Player-specific data is retrieved and managed dynamically.
- Multiplayer features are designed around networked gameplay.
- UI presentation is kept separate from gameplay and backend logic.

---

**Developer:** [Nurullah Karakuş](https://github.com/nurullahkarakus) · [LinkedIn](https://www.linkedin.com/in/nurullahkarakus/) · [Snowmech](https://snowmech.com) · [YouTube](https://www.youtube.com/@Snowmechdev)
