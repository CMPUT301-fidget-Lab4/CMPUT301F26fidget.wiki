## Overview

The app opens the dashboard for returning users and offers signup when it finds no profile.

## Firebase sign-in

`AppSetup` signs in with Firebase and looks up the profile ID. `UserRepository` checks Firestore for that profile, and the app offers a retry if the Firebase connection fails during startup.

## Welcome and signup

### HomeScreen

The welcome screen follows the profile lookup state.

| Responsibilities | Collaborators |
|---|---|
| Show a loading indicator while the profile lookup is pending and an error message if it fails. | `AuthState` |
| Offer **Sign up** when the lookup finds no profile and open the signup form on request. | `AuthState`, `Signup`, `NavController` |
| Open the dashboard when the lookup finds the current profile and remove the welcome screen from the back stack. | `AuthState`, `MainScreen`, `NavController` |

### Signup

The signup form submits a profile for the current Firebase session.

| Responsibilities | Collaborators |
|---|---|
| Collect a name, email address, phone number, and one account type. The form offers Entrant, Campsite Owner, and Admin, and requires a value for every field. | `User` |
| Build a `User` with the resolved profile ID and pass it to the registration callback, which submits a write to `users/{profileId}`. | `CampsiteApp`, `UserRepository`, `User` |
| Request dashboard navigation as soon as the write is submitted and clear the welcome and signup screens from the back stack. | `MainScreen`, `NavController` |

The form offers Admin. The checked-in Firestore rules allow self-registration for Entrant and Campsite Owner only.
