## Dashboard and profiles

### MainScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Welcome the signed-in user by name and show their latest lottery result when available. | `NotificationsScreen` |
| Provide access to campsite search, joined lotteries, reservations, messages, notifications, and the user's profile. | `CampsiteListScreen`, `LotteryInformationScreen`, `ReservationMenuScreen`, `ConversationListScreen`, `NotificationsScreen`, `ProfileScreen` |
| Offer campsite owners and admins shortcuts to create lotteries and view their campsites. Show owners their campsite lotteries and give admins access to all active lotteries and profile administration. | `CreateLotteryScreen`, `CampsiteListScreen`, `LotteryInformationScreen`, `AdminProfilesView` |

### ProfileScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Show the user's name, email, phone number, and read-only account type. | — |
| Let the user edit their contact details and lottery alert preference, save or discard changes, and see save errors. | `NotificationsScreen` |
| Ask for confirmation before deleting the profile. Return to the welcome screen after successful deletion and display an error if deletion fails. | `HomeScreen`, `NavController` |
| Display the App Policy & Guidelines placeholder button. | — |

### AdminProfilesView `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Let admins browse profiles and see each user's name, account type, email, and phone number. | `MainScreen` |
| Ask for confirmation before deleting a selected profile and display an error if deletion fails. | — |

## Campsites

### CampsiteListScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Display all campsites in the search view or the signed-in user's campsites in **View my campsites**. | `MainScreen` |
| Filter by location, minimum capacity, and a selected date. Show availability messages and offer a retry when date availability fails to load. | `AdaptiveDatePickerDialog` |
| Show campsite capacity and active lottery information, including waitlist size and registration deadline where available. Open the selected campsite's details. | `CampsiteDetailsScreen` |
| Offer **Register a new campsite** to campsite owners and admins from both **Search for campsites** and **View my campsites**. | `RegisterCampsiteScreen` |

### CampsiteDetailsScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Show campsite information, including its address, amenities, capacity, rating, rules, and photo when available. | `CampsiteListScreen` |
| Display lottery and waitlist status. Let eligible entrants and admins join or leave a waitlist and show the result of the action. | `LeaveWaitlistButton` |
| Show **Edit Campsite** to the profile that owns the campsite. | `EditCampsiteScreen` |
| Display the campsite's ratings and reviews section. | `CampsiteFeedbackSection` |

### RegisterCampsiteScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Provide a registration form for campsite owners and admins with fields for name, address, amenities, capacity, tags, and rules. | `CampsiteListScreen` |
| Show errors for missing fields, invalid capacity, duplicate names, or an address that cannot be found. | — |
| Submit the completed form and return to the campsite list. | `CampsiteListScreen`, `NavController` |

### EditCampsiteScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Let the campsite's owner edit its address, amenities, capacity, tags, and rules. | `CampsiteDetailsScreen` |
| Show validation or save errors and return to campsite details after saving successfully or cancelling. | `CampsiteDetailsScreen`, `NavController` |

### CampsiteFeedbackSection `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Show the average rating, rating count, and posted reviews on campsite details. | `CampsiteDetailsScreen` |
| Let eligible users submit or update their own star rating and written review. Show success or error feedback. | — |
| Give admins separate controls to remove ratings and reviews. | — |

## Lotteries

### LotteryInformationScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Present **My joined lotteries**, **My campsite lotteries** for campsite owners, or **All active lotteries** for admins using the same screen. | `MainScreen` |
| Show the associated campsites, registration dates, waitlist size and capacity, and number of winners to select. | — |
| Show joined users whether they are registered, selected, or not selected. Offer withdrawal when the lottery allows it. | `LeaveWaitlistButton` |
| Offer **View waitlist** and **Edit listing** on management views when the user is eligible for those actions. | `LotteryWaitlistScreen`, `EditLotteryScreen` |

### LotteryWaitlistScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Open the participant list for an authorized campsite owner or admin. Show an unavailable or access message when the list cannot be displayed. | `LotteryInformationScreen`, `WaitlistScreen` |

### WaitlistScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Show the lottery's campsites, waitlist count and capacity, and recorded sign-ups after a draw. | `LotteryWaitlistScreen` |
| List participants by name and show their email and phone number when contact details are enabled. Indicate when a participant's profile is unavailable. | — |

### CreateLotteryScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Present the first step of lottery creation. Let an owner or admin choose a primary campsite and optionally add other eligible campsites. | `MainScreen` |
| Collect the number of winners, waitlist capacity, and registration dates and times. Display validation errors and offer **Next** to pick booking periods. | `LotteryDateTimeFields`, `PickBookingPeriodsScreen` |

### PickBookingPeriodsScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Present the second step of lottery creation. Summarize the selected campsites, winner count, and registration deadline. | `CreateLotteryScreen` |
| Let the user set a shared booking period or separate periods by campsite. Show creation progress and validation or save errors. | `BookingPeriodFields` |

### EditLotteryScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Prefill an eligible listing's registration dates, winner count, and waitlist capacity. Show an access message when editing is unavailable. | `LotteryInformationScreen`, `LotteryDateTimeFields` |
| Show when the booking schedule is loading or unavailable, prevent saving without it, and display validation or save errors. Return to the previous view on success. | `LotteryInformationScreen`, `NavController` |

### LeaveWaitlistButton `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Show **Leave waitlist** to eligible participants, indicate when withdrawal is in progress, and tell the containing screen whether it succeeded. | `CampsiteDetailsScreen`, `LotteryInformationScreen` |

## Reservations and booking periods

### ReservationMenuScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Offer **Current reservations**, **Past reservations**, and **Cancelled reservations**. Open the selected category. | `MainScreen`, `ReservationScreen` |

### ReservationScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Show the selected reservation category and its invitations, stays, or cancelled records according to the user's role. Display dates, campsite names, and reservation status. | `ReservationMenuScreen` |
| Let entrants reserve, decline, cancel, or rebook when eligible. Give owners and admins the applicable rejection, cancellation, and reversal controls. | `ReserveDialog` |
| Let participants in an active reservation open its conversation. Give campsite owners and admins access to booking period management. | `ConversationScreen`, `ManageBookingPeriodsDialog` |
| Show loading, saved-data, empty, and error states. Offer a retry when reservations fail to load. | — |

### ReserveDialog `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Let the user choose an available campsite and select the first and last nights of their stay. Show when a stay includes an unavailable night. | `ReservationScreen` |
| Display the selected campsite's rules and policy links. Require acceptance before confirming the reservation and show booking errors in the dialog. | `ReservationScreen` |

### ManageBookingPeriodsDialog `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Let campsite owners and admins select a lottery they can manage and see its existing booking periods. | `ReservationScreen` |
| Let the user edit the default booking period and optional periods for individual campsites. Show missing schedule, validation, and save errors. | `BookingPeriodFields` |

## Notifications and messages

### NotificationsScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| List lottery result messages addressed to the current user. Show loading, saved-data, empty, and error states. | `MainScreen` |
| Return to the dashboard through the on-screen Back button or Android Back. Use the welcome screen if the current profile is unavailable. | `MainScreen`, `HomeScreen`, `NavController` |

### ConversationListScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Group the user's messages by reservation. Show the other participant, latest message, timestamp, and unread count for each conversation. | `MainScreen` |
| Open the selected conversation and offer admins access to the owner message log. | `ConversationScreen`, `MessageLogScreen` |

### ConversationScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Show the conversation for a reservation and mark incoming messages as read when viewed. | `ConversationListScreen`, `ReservationScreen` |
| Let the participant compose and send a message. Show a failure message when sending fails and adapt the composer to short screens. | — |

### MessageLogScreen `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Let admins review messages sent from campsite owners to entrants. Show the sender, recipient, campsite, message, and timestamp. | `ConversationListScreen` |
| Show an access message for users without admin access and an empty state when there are no messages. | — |

## Shared date and time controls

### BookingPeriodFields `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Show the default booking start and end fields. Reveal individual campsite fields when separate booking periods are selected. | `PickBookingPeriodsScreen`, `ManageBookingPeriodsDialog`, `LotteryDateTimeFields` |

### LotteryDateTimeFields `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Display separate date and time controls for a registration or booking value. Preserve the other part of the selection when the user changes only the date or time. | `CreateLotteryScreen`, `EditLotteryScreen`, `BookingPeriodFields`, `AdaptiveDatePickerDialog`, `AdaptiveTimePickerDialog` |

### AdaptiveDatePickerDialog `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Let the user select and confirm a date. Use text input when screen space or font size makes the calendar less suitable. | `CampsiteListScreen`, `LotteryDateTimeFields` |

### AdaptiveTimePickerDialog `<< View >>`

| Responsibilities | Collaborators |
| --- | --- |
| Let the user select and confirm a time. Use text input when screen space or font size makes the clock controls less suitable. | `LotteryDateTimeFields` |