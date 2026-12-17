[← Back](../README.md)

# Avatar Management & Animation System

<table>
  <tr>
    <td width="50%">
      <img src="../assets/avatars/avatars-1.gif" alt="Avatar selection screen" width="100%">
    </td>
    <td width="50%">
      <img src="../assets/avatars/avatars-2.gif" alt="Adding a new Ready Player Me avatar" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="../assets/avatars/avatars-3.gif" alt="Removing an avatar" width="100%">
    </td>
    <td width="50%">
      <img src="../assets/avatars/avatars-4.gif" alt="Character animation selection wheel" width="100%">
    </td>
  </tr>
</table>

## Avatar selection & management

The avatar selection screen retrieves all Ready Player Me avatars associated with the authenticated user.

Each avatar is downloaded as a GLB model and stored locally. Before displaying an avatar, the system checks whether a local copy exists and verifies whether an updated version is available. If an update is detected, the cached model is replaced with the latest version.

The selection interface displays up to three avatars simultaneously. Users can navigate through their collection using the left and right navigation controls. Navigation is index-based and stops at the first and last available avatars rather than looping continuously.

Selecting an avatar triggers a transition animation before confirming the selection.

## Adding new avatars

Users can add new avatars using a Ready Player Me URL or shortcode.

The submitted identifier is first validated through the backend. If the avatar is valid, it is registered under the authenticated user's account, downloaded as a GLB model, and stored locally.

The entire process happens within seconds, allowing the newly added avatar to become available in the selection interface almost immediately.

## Avatar removal

Users can remove the currently displayed avatar directly from the interface.

Removal requests are sent to the backend first. The avatar is removed from the local collection only after the API confirms that the operation was successful.

If the API or database connection is unavailable, the removal is not completed. This prevents the local collection from becoming inconsistent with the user's stored account data.

Previously removed avatars can be added again using their Ready Player Me URL or shortcode.

## Character animation system

The animation interface provides a character-specific animation selection system with a hierarchical category structure.

Animation options are organized into three character groups:

- **Masculine**
- **Feminine**
- **Shared**

The animation menu uses categories such as Emotions, with subcategories like Happy. Options are represented through icons rather than text-heavy lists.

The selection interface appears as a radial wheel in the center of the screen, similar to Fortnite's emote selection wheel.

During animation playback, the other displayed avatars are intentionally hidden, keeping the focus on the selected character.

## Backend integration & local caching

Avatar management is integrated with the custom-built C#/.NET backend and MySQL database.

- **Account association:** Each user's avatar collection is maintained separately.
- **Remote validation:** Avatar URLs and shortcodes are checked before registration.
- **GLB retrieval:** Character models are downloaded from Ready Player Me.
- **Local caching:** Downloaded models are stored locally to avoid unnecessary repeated downloads.
- **Update detection:** Cached models are checked for newer versions before being displayed.
- **Data consistency:** Avatar removal is confirmed by the backend before the local copy is deleted.

This approach combines remote account management with local asset availability, allowing users to manage and switch between their avatars without repeatedly downloading unchanged models.
