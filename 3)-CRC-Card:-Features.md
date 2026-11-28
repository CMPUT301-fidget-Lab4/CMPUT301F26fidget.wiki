# CRC Card — Features

## Profiles

### User `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Store the device ID, contact details, and one account type in `userType`. | `UserRepository` |
| Store campsite ownership references, joined lottery references, and the lottery alert preference. Each `JoinedLottery` records a lottery ID and campsite name. | `JoinedLottery`, `LotteryRepository`, `NotificationRepository` |

### AuthState `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Represent the account lookup state as `Loading`, `NotRegistered`, `LoggedIn(user)`, or `Error`. | `UserRepository`, `HomeScreen` |

### UserRepository `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Observe profiles in Firestore, identify the current profile by Android device ID, and publish the account lookup state. Skip cached snapshots for the account lookup. | Firestore, `User`, `AuthState` |
| Create, update, find, and delete profiles. Apply profile deletion and its related cleanup in a transaction. | `User`, `ProfileDeletionPlan` |
| Resolve joined lotteries and authorized waitlist views using the latest loaded profiles and lotteries. | `LotteryRepository`, `LotteryInformationScreen`, `LotteryWaitlistScreen` |

### ProfileDeletionPlan `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Identify affected campsite, lottery, reservation, booking, and notification records during profile deletion. | `UserRepository` |
| Calculate the document updates and removals that the deletion transaction applies. | `UserRepository` |

## Campsites

### Campsite `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Store the campsite name, owner ID, location, amenities, maximum occupancy, photo data, tags, rating, and terms and conditions. | `CampsiteLocation`, `CampsiteRepository`, `FeedbackRepository` |
| Expose the live lottery and booking schedule collections associated with the campsite. | `Lottery`, `BookingSchedule`, `CampsiteRepository` |

### CampsiteLocation `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Store the campsite address and optional geographic coordinates. | `Campsite`, `CampsiteRepository` |
| Look up an address with Android's geocoder and report whether it resolved. | Android `Geocoder`, `RegisterCampsiteScreen`, `EditCampsiteScreen` |

### CampsiteRepository `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Observe Firestore campsite records and provide a live list and lookup by campsite ID. | Firestore, `Campsite`, `CampsiteListScreen` |
| Create, update, and delete campsite records. Check an occupancy reduction against existing bookings before saving it. | `Campsite`, `LotteryRepository` |
| Attach current lottery and booking schedule data to each loaded campsite. | `LotteryRepository`, `BookingScheduleRepository` |

## Lotteries

### Lottery `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Store the lottery ID, owner and creator IDs, participating campsites, registration window, winner count, and waitlist capacity. | `Registration`, `Campsite`, `LotteryRepository` |
| Represent waitlist membership, recorded winners, and whether the lottery has been drawn. | `User`, `LotteryRepository` |
| Link to the booking schedule through `BookingScheduleReference`, using the lottery ID as the schedule ID. | `BookingScheduleReference`, `BookingScheduleRepository` |

### Registration `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Store the start and end of lottery registration. Determine whether registration is open, including the start time and excluding the end time. | `Lottery`, `AlbertaTime` |

### LotteryRepository `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Observe current and historical lotteries in Firestore. Keep the copies of a shared lottery consistent across its participating campsites. | Firestore, `Lottery`, `CampsiteRepository` |
| Validate lottery creation and listing changes, including ownership, registration dates, waitlist limits, and booking periods. Create or update the associated schedule when the operation requires it. | `CreateLotteryController`, `BookingSchedule`, `BookingScheduleRepository` |
| Process waitlist joins and withdrawals. Update lottery membership and the participant's joined-lottery record in the same transaction. | `Lottery`, `User`, `CampsiteDetailsScreen`, `LotteryInformationScreen` |
| Draw eligible lotteries after registration closes. Record the winners, close the draw, create reservation invitations, and write pending notification work in one transaction. | `MainActivity`, `Reservation`, `NotificationRepository` |

## Booking schedules and reservations

### BookingSchedule `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Represent a lottery's shared booking window, optional per-campsite windows, and confirmed bookings. | `Lottery`, `BookingScheduleRepository` |
| Calculate available and booked nights. Check the full stay against the campsite's booking window, capacity, and the one-booking-per-entrant rule. | `Reservation`, `ReservationRepository`, `AlbertaTime` |
| Add or release a booking when its reservation changes. | `Reservation`, `ReservationRepository` |

### BookingScheduleRepository `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Read schedules from `bookingSchedules/{lotteryId}` and convert Firestore records to and from `BookingSchedule`. | Firestore, `BookingSchedule`, `LotteryRepository`, `ReservationRepository` |
| Observe the schedule collection and provide a catalog indexed by campsite, with loading, cached-data, and error information. | `CampsiteRepository`, `CampsiteListScreen` |

### Reservation `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Record the lottery, entrant, owner, campsite, stay dates, and status. The statuses are invited, reserved, declined, cancelled, and rejected. | `Lottery`, `User`, `Campsite`, `ReservationRepository` |
| Apply reservation transitions and determine whether a record is active, past, or eligible for date selection. | `BookingSchedule`, `AlbertaTime`, `ReservationRepository` |

### ReservationRepository `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Observe reservations by entrant, by campsite owner, or across the collection for the admin view. Report loading errors and whether results came from cache. | Firestore, `Reservation`, `ReservationScreen` |
| Process booking, decline, cancellation, rejection, and reversal of rejection. Read current reservation and schedule data in the transaction and update the associated booking when needed. | `Reservation`, `BookingSchedule`, `BookingScheduleRepository` |

### AlbertaTime `<< Utility >>`

| Responsibilities | Collaborators |
| --- | --- |
| Supply the application's fixed UTC−06:00 offset for registration deadlines, booking dates, and related comparisons. | `Registration`, `BookingSchedule`, `Reservation`, `FeedbackEligibility` |

## Lottery notifications

### AppNotification `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Represent a lottery win or loss message with a recipient ID, lottery ID, message, timestamp, and delivery acknowledgment flag. | `NotificationRepository`, `LotteryNotificationInbox`, `AndroidLotteryNotificationPresenter` |

### LotteryNotificationInbox `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Hold the current profile's notification list and its loading, cached-data, and error states. | `NotificationRepository`, `NotificationsScreen`, `MainScreen` |

### NotificationRepository `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Observe pending, committed lottery results. Create win and loss notification records in batches using stable document IDs so retries preserve existing results. | Firestore, `LotteryRepository`, `AppNotification` |
| Observe the current profile's inbox and publish it for in-app display. | `LotteryNotificationInbox`, `NotificationsScreen`, `MainScreen` |
| Deliver eligible unread results through the Android presenter and acknowledge a result after the presenter reports a successful post. Keep in-app results available when device alerts are turned off. | `MainActivity`, `AndroidLotteryNotificationPresenter` |

### AndroidLotteryNotificationPresenter `<< Adapter >>`

| Responsibilities | Collaborators |
| --- | --- |
| Convert lottery results to Android notifications and post them in the lottery results channel when app permission, notification settings, and channel settings allow it. | `AppNotification`, Android `NotificationManager`, `NotificationRepository` |

`MainActivity` starts the draw checks and notification observers while the activity is in the `STARTED` lifecycle state. The lottery draw records the result and creates invitations before the notification observer processes the pending notification work.

## Messages

### Message `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Represent a message tied to a reservation, with sender and recipient IDs, campsite and lottery references, text, timestamp, and read state. | `Reservation`, `User`, `MessageRepository` |
| Check that a sender belongs to the active reservation and that the message text is valid. Identify the other participant and whether the message is addressed to the current user. | `Reservation`, `User`, `MessageRepository` |

### MessageRepository `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Check the current reservation before saving a message from its owner or entrant. | Firestore, `Message`, `Reservation` |
| Observe personal conversations and unread totals. Mark incoming messages read when the recipient opens the conversation. | `ConversationListScreen`, `ConversationScreen` |
| Provide the admin log of messages sent from campsite owners to entrants. | `MessageLogScreen` |

## Ratings and reviews

### Rating `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Represent an entrant's campsite rating with a value from one to five stars and creation and update timestamps. | `Campsite`, `FeedbackRepository`, `RatingTotals` |

### Review `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Represent an entrant's written campsite review. Trim the text, require a nonempty review of at most 1,000 characters, and track whether it has been edited. | `Campsite`, `FeedbackRepository` |

### RatingTotals `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Maintain the total stars and rating count. Calculate the average and adjust the totals when a rating is added, changed, or removed. | `Rating`, `FeedbackRepository`, `Campsite` |

### FeedbackEligibility `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Determine whether the user has a reserved stay at the campsite whose check-in time has already started. | `Reservation`, `AlbertaTime`, `FeedbackRepository` |

### FeedbackRepository `<< Model >>`

| Responsibilities | Collaborators |
| --- | --- |
| Check stay eligibility and save one rating and one review per entrant per campsite. Observe the campsite's ratings and reviews. | Firestore, `FeedbackEligibility`, `Rating`, `Review`, `CampsiteFeedbackSection` |
| Update the campsite's rating totals and average in the same transaction as a rating change. Let admins remove ratings and reviews independently. | `RatingTotals`, `Campsite`, `CampsiteFeedbackSection` |

## App and feature coordination

### MainActivity `<< Controller >>`

| Responsibilities | Collaborators |
| --- | --- |
| Read the Android device ID at startup, initialize the repositories, and supply the current profile, account state, and callbacks to the navigation host. | `Settings.Secure`, `UserRepository`, `CampsiteApp` |
| Run lottery draw checks and notification observers while the activity is at least `STARTED`. Request Android notification permission when an opted-in profile needs it. | `LotteryRepository`, `NotificationRepository`, `AndroidLotteryNotificationPresenter` |
| Close the campsite and profile listeners when the activity is destroyed. | `CampsiteRepository`, `UserRepository` |

### CampsiteApp `<< Controller >>`

| Responsibilities | Collaborators |
| --- | --- |
| Define the welcome, signup, dashboard, and feature routes. Supply each screen with the state and callbacks it needs. | `NavHost`, `HomeScreen`, `Signup`, `MainScreen` |
| Use the same handler for Android Back and the on-screen Back button in Notifications. Return to the dashboard when a profile is available or to the welcome screen otherwise. | `NotificationsScreen`, `MainScreen`, `HomeScreen`, `NavController` |

### CreateLotteryController `<< Controller >>`

| Responsibilities | Collaborators |
| --- | --- |
| Ask the lottery repository which campsites the user can select and delegate validation of the registration and booking options. | `LotteryRepository`, `CreateLotteryFlow` |
| Convert validated form fields and submit the lottery through the repository. Prevent duplicate submissions while creation is in progress. | `Registration`, `BookingSchedule`, `LotteryRepository` |
| Expose creation progress and report success or failure for the submitted lottery. | `CreateLotteryFlow` |

### CreateLotteryFlow `<< Controller >>`

| Responsibilities | Collaborators |
| --- | --- |
| Preserve form values as the user moves between lottery setup and booking period selection. Handle forward and Back navigation between the two steps. | `CreateLotteryScreen`, `PickBookingPeriodsScreen`, `NavController` |
| Display creation progress and errors. Return to the previous route after successful creation. | `CreateLotteryController`, `NavController` |

### LotteryNotificationViewModel `<< ViewModel >>`

| Responsibilities | Collaborators |
| --- | --- |
| Retain the same `NotificationRepository` instance across activity recreation, preserving its in-memory tracking of alerts already posted. | `MainActivity`, `NotificationRepository` |