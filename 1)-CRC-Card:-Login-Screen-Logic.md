### HomeScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Show the welcome screen and a loading indicator while the app checks for an account. | — |
| Show **Sign up** if no account is found. Open the signup form when tapped. | `Signup`, `NavController` |
| Show an error message if the account check fails. | — |
| Open the dashboard automatically for returning users and remove the welcome screen from the back stack. | `MainScreen`, `NavController` |

### Signup `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Display fields for name, email, and phone number. | — |
| Let the user select one account type from Entrant, Campsite Owner, and Admin. Highlight the selected option. | — |
| Show an error when the user submits with a missing field or account type. | — |
| Submit the completed form and immediately request navigation to the dashboard. Remove the welcome and signup screens from the back stack. | `MainScreen`, `NavController` |