[← Back](../README.md)

# Messaging System & Backend Integration

This system combines real-time messaging, persistent chat history, gift notifications, and game-wide announcements through my custom C#/.NET REST API and MySQL backend.

## 1. Real-Time Messaging & Chat History

![Live Messaging](../assets/message/message-1.gif)

I implemented a messaging system that supports both real-time communication and persistent message storage.

- When a message is sent, it is delivered to the recipient in real time when they are online.
- At the same time, the message is saved through the REST API, keeping the conversation history available.
- Messages can still be sent when the recipient is offline. They remain stored and become available when the recipient returns.
- Conversations maintain their chat history, similar to messaging platforms such as WhatsApp or Facebook.
- Messages can also be deleted through the messaging interface.

I use two separate systems for real-time delivery and persistent storage. This avoids relying on continuous API polling just to check for new messages.

## 2. Gift Box & Sticker History

![Gift Box](../assets/message/message-2.gif)

The Gift Box displays stickers received from other players, with all information retrieved dynamically through the API.

Each gift includes:
- The sticker that was received.
- The sender's information.
- The friendship points awarded by the gift.
- The date and time it was sent.

Received gifts can also be deleted from the Gift Box.

Sticker information is not hardcoded into the interface. The game retrieves it from the backend, allowing sticker data and presentation to be updated without rebuilding the game.

## 3. Game Updates & Global Announcements

![Game Updates](../assets/message/message-3.gif)

I also implemented a system for distributing game announcements to all players.

- New announcements can be created through the API using the `GameUpdate` endpoint.
- I use Swagger to submit and test these update messages.
- Players receive the announcements through the in-game messaging interface.
- Messages can include external URLs, which are displayed as clickable links.

This provides a way to communicate updates and important information to players without requiring a new game build for every announcement.

## Message Management

All message sections also support bulk actions:

- **Mark All as Read:** Marks all messages in the relevant section as read.
- **Delete All:** Deletes all messages in the relevant section.

The interface provides the basic interaction layer, while message storage, retrieval, delivery, gift information, and update announcements are handled through my backend systems.
