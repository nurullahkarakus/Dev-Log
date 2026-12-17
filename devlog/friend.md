[← Back](../README.md)

# Friend System & Social Backend Integration

<table>
  <tr>
    <td width="50%">
      <img src="../assets/friend/friend-1.gif" alt="Friend list and social overview" width="100%">
      <p align="center"><sub>Friend list and relationship overview</sub></p>
    </td>
    <td width="50%">
      <img src="../assets/friend/friend-2.gif" alt="Player search and friend management" width="100%">
      <p align="center"><sub>Player search and friend management</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="../assets/friend/friend-3.gif" alt="Incoming and outgoing friend requests" width="100%">
      <p align="center"><sub>Incoming and outgoing requests</sub></p>
    </td>
    <td width="50%">
      <img src="../assets/friend/friend-4.gif" alt="Direct messages and sticker gifts" width="100%">
      <p align="center"><sub>Direct messages and sticker gifts</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="../assets/friend/friend-5.gif" alt="Friendship type management" width="100%">
      <p align="center"><sub>Friendship type management</sub></p>
    </td>
  </tr>
</table>

## Friend List & Relationship Data

I developed a friend management interface connected to my custom-built backend.

When opening the friend list, the application sends a GET request to retrieve the user's current friends and friend requests.

For each friend, I retrieve their Ready Player Me profile information and user photos associated with their selected character emotion. These images are retrieved from the database and checked against their update timestamps to determine whether a refresh is needed.

Selecting a friend displays additional relationship information, including:

- Friendship type
- Friendship score
- Profile photos representing the friend's selected Ready Player Me emotions

The interface also provides separate views for incoming and outgoing friend requests.

## Player Search & SMCode

I implemented a player search system that queries the database as the user types. Search results are updated with each keystroke, allowing players to find other accounts without needing to open their existing friend list.

Players can be searched using either their account name or **SMCode**, a unique short code system I created for player identification.

The available actions depend on the relationship status:

- **Not a friend:** A friend request can be sent.
- **Already a friend:** A check indicator confirms the relationship, and a delete action allows the player to remove that friend directly from search results.

This means friend management is not restricted to the existing friend list.

## Friend Request Management

I implemented separate interfaces for incoming and outgoing friend requests.

Outgoing requests can be cancelled, while incoming requests can be accepted or rejected.

All these operations are processed through the API first. The interface updates its state only after receiving a successful response from the backend.

When an outgoing request is accepted, it is automatically removed from the pending requests list. The same API-driven approach is used for sending, cancelling, accepting and rejecting requests.

## Direct Messages & Friendship Progression

I implemented direct messaging directly from the friend list, without opening a separate chat window.

Players can also send sticker gifts to their friends. These interactions contribute to the friendship score between the two users.

Friendship data is maintained individually for each user relationship. Each pair of players has its own friendship score and relationship type, rather than sharing a global value.

This allows relationships to progress independently depending on interactions between specific players.

## Friendship Type Management

I also implemented a dedicated interface for changing the friendship type between two players.

Friendship types and scores are managed individually for each relationship and retrieved through the backend.

This keeps relationship information consistent with the stored user data rather than relying on fixed values inside the game client.

## Backend & Database Architecture

I built the social system around my custom C#/.NET REST API and MySQL database.

The backend manages the core social data, including:

- Friend relationships
- Incoming and outgoing requests
- Player search and SMCode identification
- Friendship types and individual relationship scores
- Direct messages and sticker gift interactions
- Ready Player Me profile information and user photos

The client communicates with the backend through API requests instead of maintaining these relationships as local or hardcoded data.

I designed the system as a live, API-driven social feature, keeping user relationships and interactions synchronized with the backend.
