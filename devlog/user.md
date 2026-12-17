[← Back](../README.md)

# User Profiles, Avatar Images & Wallet Integration

This system manages player data, profile images, avatar expressions, and wallet information through my custom C#/.NET REST API and MySQL backend.

## 1. User Data Retrieval

![User Data Retrieval](../assets/user/user-1.gif)

I implemented a user lookup system that retrieves player data using either a username or a unique SMCode.

I can submit lookup requests through the API and inspect the returned user data using Swagger. This allows player information to be retrieved dynamically rather than relying on locally hardcoded values.

## 2. User Profiles & Dynamic Avatar Images

![User Profile](../assets/user/user-2.gif)

The profile interface displays user details and their selected avatar's expressions and poses.

Instead of displaying the 3D avatar directly, I use a collection of approximately 12 PNG images generated from different emotion and pose combinations. These images serve as the user's profile image, which other players can see throughout the system.

The image management process works as follows:

- After a user saves a Ready Player Me avatar URL, I generate and organize a collection of expression and pose images for that avatar.
- The generated images and their metadata are stored in the backend database.
- When the profile is displayed, the appropriate image is retrieved and shown directly as a PNG.
- Image update timestamps are checked to determine whether a newer version needs to be downloaded.
- Images are downloaded when needed and made available locally for subsequent use.

This approach avoids repeatedly downloading unnecessary images and prevents storing redundant image data in the game client or database.

I handle this workflow through my backend and integrate it into Unreal Engine using C++.

## 3. Avatar Poses & Player Wallet

![User Wallet](../assets/user/user-3.gif)

This section demonstrates avatar pose selection and the player's Wallet interface.

Each user has an individual wallet. The displayed wallet information, including its visual elements, amounts, and details, is retrieved from the backend database.

The interface displays the user's own wallet data at runtime, keeping the information connected to the correct player account rather than using predefined values.

The GIF focuses on the wallet overview and its presentation rather than the individual wallet contents or transaction details.

## Backend-Driven Player Data

Across these features, I use the backend as the central source of player information.

- User lookup through username and SMCode.
- Individual player profile data.
- Avatar expression and pose image management.
- Image update tracking and on-demand retrieval.
- User-specific wallet information.

The interface is intentionally kept lightweight. Data retrieval, storage, image management, and account-specific information are handled by my custom backend and integrated into Unreal Engine through C++.
