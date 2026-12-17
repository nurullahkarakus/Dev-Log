[← Back](../README.md)

# Multiplayer Lobby & Session Management

<table>
  <tr>
    <td width="50%">
      <img src="../assets/lobby/lobby-1.gif" alt="EOS login and lobby entry" width="100%">
      <p align="center"><sub>EOS authentication and lobby entry</sub></p>
    </td>
    <td width="50%">
      <img src="../assets/lobby/lobby-2.gif" alt="Independent lobby instances for two clients" width="100%">
      <p align="center"><sub>Independent lobby instances</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="../assets/lobby/lobby-3.gif" alt="Party members selecting a game mode" width="100%">
      <p align="center"><sub>Party formation and mode selection</sub></p>
    </td>
    <td width="50%">
      <img src="../assets/lobby/lobby-4.gif" alt="Friend invitation, avatar synchronization and match transition" width="100%">
      <p align="center"><sub>Friend invitations and multiplayer transition</sub></p>
    </td>
  </tr>
</table>

## EOS Authentication & Lobby Entry

I integrated Epic Online Services (EOS) authentication to handle player login and entry into the multiplayer environment.

After logging in, players can select a game mode and enter its lobby through a loading transition.

The first GIF demonstrates two separate clients during this process, including a client waiting while the other completes its entry.

## Independent Lobby Instances

One of the main challenges I addressed was the default behavior encountered when testing multiplayer sessions directly through the Unreal Engine editor.

During editor testing, multiple clients can automatically join the same session environment, including the server instance.

I changed this behavior so that each client can enter and remain in its own independent lobby instead of automatically sharing the same lobby.

This also allows one client to enter the game while another client remains in the waiting state without being forced into the same lobby.

I implemented this separation to make lobby behavior more consistent with the intended player experience.

## Party Interface & Game Mode Selection

I created a Fortnite-inspired lobby interface where players can form parties and select a game mode together.

The interface provides a central place for party members to prepare before entering a match.

The visual design takes inspiration from Fortnite's lobby presentation, while the underlying systems are independently implemented.

## Friend Invitations & Party Joining

I connected my custom friend system to the multiplayer lobby flow.

Players can send invitations directly to their friends through the in-game friend interface. These invitations use my own social system rather than EOS friend requests.

When an invitation arrives, the receiving player sees an on-screen notification. Accepting it adds that player to the inviting player's lobby.

This connects the social backend with the multiplayer session management system.

## Runtime Avatar Synchronization

Players use their selected Ready Player Me avatars inside the lobby.

When a player joins, I synchronize their selected avatar with the other players in the lobby. This allows connected clients to see the correct avatar representation of each player.

I designed this flow to keep avatar presentation consistent across connected players.

## Ready State & Match Transition

Once party members are in the same lobby, they can prepare for the match using the Ready system.

After the party members are ready, the host can initiate the match transition.

The clients then move from the lobby environment into the gameplay level, where both players spawn together in the same multiplayer session.

## Technical Implementation

I developed the lobby flow by connecting several independently implemented systems:

- Epic Online Services authentication
- Independent lobby management
- Custom friend and invitation system
- Ready Player Me avatar integration
- Multiplayer avatar synchronization
- Party readiness and match transition

The underlying gameplay and system logic is implemented in C++ using Unreal Engine 5.
