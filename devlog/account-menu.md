[← Back](../README.md)

# Account Menu & Character Integration

<p align="center">
  <img src="../assets/account-menu/account-menu-1.gif" alt="Account menu displaying different user characters" width="100%">
</p>

## User-specific character display

The account menu displays the logged-in user's Ready Player Me character through a set of six emoji-based menu options.

Character data is handled through a custom-built REST API developed with C# and .NET. Each account is associated with its own character model, ensuring that the correct character is displayed for the authenticated user.

## Model retrieval and update management

GLB character models are not bundled with the application by default. Instead, the system checks whether the required model is already available locally.

If the model is missing, it is retrieved through the backend. The system then checks whether the retrieved model differs from the locally stored version. If an update is detected, the previous file is replaced with the new one and saved locally.

## Interactive menu

The menu includes hover-based interactions, providing visual feedback as the user moves across its options.

## Multi-account testing

The system was tested using two different user accounts. Each account loaded and displayed its own Ready Player Me character, demonstrating that character retrieval and display are correctly tied to the authenticated user.
