
### HomeScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Show a loading indicator while the app checks for a profile. | `AuthState` |
| Show **Sign up** when the lookup finds no profile. Show an error when the lookup fails. | `AuthState`, `Signup` |
| Open the dashboard automatically when a profile is found and remove the welcome screen from the back stack. | `AuthState`, `NavController`, `MainScreen` |

### Signup `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Collect a name, email, phone number, and one account type. The choices are Entrant, Campsite Owner, and Admin. | `User` |
| Require all fields, construct a `User` with the current Android device ID, and submit it through the registration callback. | `User`, `UserRepository` |
| Request navigation to the dashboard immediately after submitting the profile. | `NavController`, `MainScreen` |

### MainActivity `<< Controller >>`

| Responsibilities | Collaborators |
| --- | --- |
| Read `Settings.Secure.ANDROID_ID` at startup and create the profile repository for that device. | `Settings.Secure`, `UserRepository` |
| Supply the current profile, account state, and registration callback to the navigation host. Close the profile listener when the activity is destroyed. | `UserRepository`, `CampsiteApp` |

### CampsiteApp `<< Controller >>`

| Responsibilities | Collaborators |
| --- | --- |
| Start navigation at `HomeScreen` and connect the welcome, signup, and dashboard routes. | `NavHost`, `HomeScreen`, `Signup`, `MainScreen` |
| Pass the current profile to the dashboard so it can show the options for that user's account type. | `User`, `MainScreen` |

### UserRepository `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Observe the Firestore `users` collection and match profiles against the current device ID. Skip cached snapshots when deciding whether the device has a profile. | Firestore, `User` |
| Start in `Loading` and publish `LoggedIn`, `NotRegistered`, or `Error` as the lookup progresses. | `AuthState`, `HomeScreen` |
| Save a new profile in Firestore using the device ID as its document ID. | Firestore, `User`, `Signup` |

### AuthState `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Represent the account lookup states `Loading`, `NotRegistered`, `LoggedIn(user)`, and `Error`. | `UserRepository`, `HomeScreen`, `User` |

### User `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Store the device ID, contact details, and a single account type in `userType`. | `Signup`, `UserRepository`, `MainScreen` |

**Navigation timing.** Returning-user navigation follows the repository's `LoggedIn` state. Signup requests dashboard navigation as soon as it submits the write, before Firestore confirms the save.