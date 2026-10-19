### LoginScreen << View >> 

| Responsibilities | Collaborators |
| --- | --- |
| Display the login screen and a button to continue. | LoginController |
| Send sign-in or device identification requests to the controller to check what in the firebase. | LoginController |
| Show a loading message while the user's information is being checked. | LoginController |
| Show an error message if the user cannot sign in. | LoginController |
| Show the roles the user is allowed to access. | LoginController |
| Send the user's selected role to the controller. | LoginController |

### LoginController << Controller >> 

| Responsibilities | Collaborators |
| --- | --- |
| Receive sign-in or device identification requests from the login screen. | LoginScreen |
| Ask the repository to identify or sign in the user using Firebase. | UserRepository which is method to access the firebase |
| Get the user's assigned roles from the repository. | UserRepository |
| Give the login screen the roles the user can access. | LoginScreen |
| Check that the selected role is one of the user's assigned roles. | UserRepository |
| Provide loading updates and error messages to the login screen. | LoginScreen |
| Choose the correct home screen and request navigation through a callback. | LoginScreen |