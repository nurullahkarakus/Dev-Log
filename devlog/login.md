[← Back](../README.md)

# Authentication, Account Management & Avatar Integration

<table>
  <tr>
    <td width="50%">
      <img src="../assets/login/eos-login.gif" alt="EOS login with two clients" width="100%">
      <p align="center"><sub>EOS authentication and player data retrieval</sub></p>
    </td>
    <td width="50%">
      <img src="../assets/login/forgot.gif" alt="Password recovery through email" width="100%">
      <p align="center"><sub>Email-based password recovery</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="../assets/login/register.gif" alt="Account registration and database integration" width="100%">
      <p align="center"><sub>Account registration and validation</sub></p>
    </td>
    <td width="50%">
      <img src="../assets/login/login-1.gif" alt="Login API request and response in Swagger" width="100%">
      <p align="center"><sub>Authentication API testing with Swagger</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="../assets/login/login-2.gif" alt="Username and password login with avatar loading screen" width="100%">
      <p align="center"><sub>Standard login and avatar loading sequence</sub></p>
    </td>
    <td width="50%">
      <img src="../assets/login/login-3.gif" alt="Login with another account and its selected avatar" width="100%">
      <p align="center"><sub>Account-specific avatar loading</sub></p>
    </td>
  </tr>
</table>

## EOS Authentication & Player Data

I integrated Epic Online Services (EOS) authentication to support player login through EOS.

After successful authentication, I use the EOS account key to retrieve the corresponding player data from my user database.

This connects the EOS identity with my own account and player data management system, allowing authenticated players to access their associated information.

The demonstration shows two clients logging in independently and retrieving their respective player data.

## Account Registration

I developed a custom registration flow connected to my backend.

During registration, the system checks both email addresses and usernames to prevent invalid or duplicate account information.

The registration process communicates with my REST API, and the resulting account data is stored in the MySQL database.

I also demonstrate the registration requests and responses through Swagger, allowing the backend operations to be inspected separately from the game client.

## Password Recovery

I implemented an email-based password recovery flow.

Players can request a password reset directly from the login interface by entering their registered email address.

If the account exists, the system sends a password reset link by email. Following the link allows the user to change their password.

I also demonstrate the corresponding API operations and response data through Swagger.

## Authentication API

I use Swagger to test and inspect the authentication endpoints independently of the game client.

The demonstration includes a login request using a username and password, along with the returned response data.

This provides a separate view of how the authentication process communicates with my backend.

## Standard Login & Avatar Loading

In addition to EOS authentication, I implemented a standard login option using a username and password.

After successful login, the player enters a loading screen where their selected Ready Player Me avatar performs a running animation, inspired by loading sequences seen in games such as Assassin's Creed.

Once loading is complete, the player's avatar is spawned into the game.

For newly registered accounts without a selected avatar, I assign one of six predefined Ready Player Me avatar URLs at random.

I also check avatar URLs and their update timestamps to determine whether locally available avatar data needs to be refreshed.

## Account-Specific Avatar Integration

I designed the login flow to retrieve the avatar associated with each individual account.

The final demonstrations show different users logging in and spawning with their respective avatars.

This connects account authentication, database-backed player information and the Ready Player Me integration into a single login flow.

## Backend & Technical Implementation

I developed the account management backend using C#/.NET REST API and MySQL.

The system includes:

- EOS authentication and player data retrieval
- Username and password authentication
- Account registration and validation
- Email-based password recovery
- Database-backed user information
- Ready Player Me avatar assignment and retrieval
- Avatar update detection

I use Swagger to test and inspect API requests and responses during development.

The game client communicates with my backend to retrieve and manage account-specific data rather than relying on hardcoded player information.

The API runs locally for this prototype. Passwords are stored in plain text to keep testing simple; a production version would hash them (for example with bcrypt) and never return them in responses.
