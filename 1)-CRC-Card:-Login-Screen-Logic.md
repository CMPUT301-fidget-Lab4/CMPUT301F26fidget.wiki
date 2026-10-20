### LoginScreen << View >>

| Responsibilities | Collaborators |
| --- | --- |
| Show the login screen and a button to continue and which roles the user can access.  | LoginController |
| Send a sign-in or device identification request to the controller. | LoginController |
| Show a loading message while the user's information is checked. | LoginController |
| Show an error message if the user cannot sign in. | LoginController |

### LoginController << Controller >>

| Responsibilities | Collaborators |
| --- | --- |
| Receive sign-in or device identification requests from the login screen. | LoginScreen |
| Ask the repository to identify or sign in the user through Firebase. |UserRepository |
| Get the roles assigned to the user. | Profile |
| Tell the login screen which roles the user can access. | LoginScreen |
| Check that the user has the selected role. | Profile |
| Tell the login screen when to show loading or error messages. | LoginScreen |

### Profile << Model >>

| Responsibilities | Collaborators |
| --- | --- |
| Keep the user's unique ID. | UserRepository |
| Keep the user's name, email, and phone number which can be updated | UserRepository |
| Keep a reference to the user's profile image. | UserRepository |
| Keep the roles assigned to the user. A user can have more than one role. | UserRepository, LoginController |
| Keep the user's notification preference. | UserRepository |
| Check whether the user has a given role. | LoginController |
| Search for a campsite | DiscoverView | 
| Join & Leave a lottery waiting list for a campsite/Opt In/Out of notifications  | Notifications  | 
| Reserve a campsite for a specific date and time and view active and past reservations. The ability to cancel reservations | Reservation | 
| View app policy & guidelines | AppPolicy |
| Rate a campsite | Campsite, Time/Date | 
| View QR Codes | QRcodeScanner |
| Have the ability to contact owners of campsites| Messages |



### AppPolicy

| Responsibilities | Collaborators |
| --- | --- |
| Display the app's policies and guidelines. | LoginScreen |


### UserRepository << Model >>

| Responsibilities | Collaborators |
| --- | --- |
| Load a user's profile and assigned roles using their user ID. | Firebase, Profile, LoginController |
| Create and save a new profile. | Firebase, Profile |
| Save changes to contact details, photo references, and notification preferences. | Firebase, Profile |
| Delete stored profile data when requested. | Firebase, Profile |
| Listen for profile changes and return updated information. | Firebase, Profile |