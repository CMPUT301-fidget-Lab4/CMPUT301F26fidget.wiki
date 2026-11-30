## Overview

These cards describe the dashboard and the screens available to each profile.

## Dashboard and profiles

### MainScreen

The dashboard shows the current profile’s available actions.

| Responsibilities | Collaborators |
| --- | --- |
| Greet the user and preview their latest received notification still marked unseen for the dashboard. | `User`, `NotificationPreviews`, `AppNotification` |
| Open campsite search, joined lotteries, personal reservations, messages, notifications, and the profile editor. | `NavController`, `CampsiteListScreen`, `LotteryInformationScreen`, `ReservationMenuScreen`, `ConversationListScreen`, `NotificationsScreen`, `ProfileScreen` |
| Offer owners and admins campsite and lottery management shortcuts. Give admins access to active lotteries, profiles, all reservations, and notification logs. | `CreateLotteryScreen`, `AdminProfilesView`, `ReservationMenuScreen`, `NotificationLogScreen` |
| Open campsite details from a scanned QR code. | `ScanCampsiteButton`, `CampsiteRoute` |

### ProfileScreen

The profile screen manages the current user’s contact details and preferences.

| Responsibilities | Collaborators |
| --- | --- |
| Display the account type as read-only. Let the user change their name, email, phone, profile image, and lottery result alert preference, then save or discard the draft. | `User`, `ProfileImageSection`, `UserRepository` |
| Request confirmation before deletion. Return to Welcome after the delete task succeeds and show the error if it fails. | `UserRepository`, `HomeScreen`, `NavController` |

### AdminProfilesView

The dashboard’s admin entry opens the profile list.

| Responsibilities | Collaborators |
| --- | --- |
| Display each supplied profile’s name, role, email, and phone number. | `MainScreen`, `User` |
| Confirm deletion, pass the selected profile to the delete callback, and report a failed task. | `UserRepository` |

## Campsites

### CampsiteListScreen

The catalogue uses this entry for both public search and the owned-campsite list.

| Responsibilities | Collaborators |
| --- | --- |
| Open the search and map for the public catalogue. In the owned list, filter by location, minimum capacity, and one night, and offer a retry if availability cannot be verified. | `CampsiteRoute`, `CampsiteSearch`, `BookingScheduleRepository`, `AdaptiveDatePickerDialog` |
| Show capacity and the current lottery on list rows. Open details using the selected document ID, and offer registration when the route supplies that action. | `CampsiteDetailsScreen`, `RegisterCampsiteScreen` |

### CampsiteSearch

The public catalogue shares its query and filters between a list and a map.

| Responsibilities | Collaborators |
| --- | --- |
| Match free-text names or a selected suggestion’s document ID. Apply tags, address, capacity bounds, and a date range to the loaded catalogue. | `Campsite`, `CampsiteSearchQuery`, `CampsiteSearchFilters`, `BookingScheduleRepository` |
| Explain when availability could not be verified. Let users switch between list and map, center on their approximate location when available, and open a campsite from a result. | `CampsiteSearchMap`, `CampsiteListScreen`, `CampsiteRoute` |

### CampsiteDetailsScreen

Campsite details brings together the listing, its current lottery, and visitor feedback.

| Responsibilities | Collaborators |
| --- | --- |
| Show the address, amenities, capacity, rating, rules, photo, and campsite QR code. Show an unavailable state when the campsite cannot be found. | `Campsite`, `CampsiteQrCode`, `CampsiteRoute` |
| Present lottery status and submit eligible join or leave actions through the controller callback. | `CampsiteController`, `CampsiteWaitlistState`, `LeaveWaitlistButton` |
| Show editing and photo controls for the owning campsite owner or an admin. Display ratings and reviews when feedback is available. | `EditCampsiteScreen`, `CampsiteController`, `CampsiteFeedbackSection` |

### ScanCampsiteButton

The scanner opens a campsite from the dashboard.

| Responsibilities | Collaborators |
| --- | --- |
| Launch the ZXing QR scanner, resolve its result through `resolveCampsiteScan`, and show an error for an invalid code or denied camera permission. | `MainScreen`, `CampsiteScanResult`, `ScanContract` |
| Pass a valid campsite name to navigation. The dashboard route lets the details screen report a missing campsite. | `MainScreen`, `CampsiteRoute`, `CampsiteDetailsScreen` |

### RegisterCampsiteScreen

Owners and admins use this form to create a campsite.

| Responsibilities | Collaborators |
| --- | --- |
| Collect the name, address, amenities, capacity, tags, rules, and optional photo, then submit a registration draft. | `CampsiteController.RegistrationDraft`, `CampsitePhotoPicker` |
| Show validation or save errors from the controller. Return to the list after a successful save or when the user backs out. | `CampsiteRoute`, `CampsiteController`, `CampsiteListScreen` |

### EditCampsiteScreen

The edit form starts from the existing campsite record.

| Responsibilities | Collaborators |
| --- | --- |
| Let the owning campsite owner or an admin change the address, amenities, capacity, tags, and rules. | `Campsite`, `CampsiteController` |
| Submit through the campsite flow, display validation or save errors, and return to details on save or cancel. | `CampsiteRoute`, `CampsiteDetailsScreen` |

### CampsiteFeedbackSection

The same feedback panel appears in campsite details and on the reservation’s review page.

| Responsibilities | Collaborators |
| --- | --- |
| Show the average, rating count, and reviews. Let eligible entrants submit stars and optional review text from check-in onward. | `CampsiteFeedbackState`, `CampsiteController`, `Rating`, `Review` |
| Let signed-in viewers like or unlike reviews, campsite owners and admins reply, and admins edit or remove feedback through the supplied callbacks. | `CampsiteController`, `FeedbackRepository`, `Review` |

### CampsiteReviewPage

The review page opens directly from a reservation’s Rate and review action.

| Responsibilities | Collaborators |
| --- | --- |
| Reuse the campsite feedback panel for the reservation’s campsite. Show an unavailable message when the campsite or feedback component is missing. | `ReservationScreen`, `CampsiteRoute`, `CampsiteController`, `CampsiteFeedbackSection` |
| Return to the reservation list through the route’s Back callback. | `CampsiteApp`, `NavController` |

## Lotteries

### LotteryInformationScreen

One screen presents joined lotteries, an owner’s campsite lotteries, or an admin’s active lotteries.

| Responsibilities | Collaborators |
| --- | --- |
| Show participating campsites, registration status and dates, waitlist size and capacity, and winner count. | `LotteryInformationRoute`, `Lottery`, `AlbertaTime` |
| Show a participant’s result and use the in-flight-aware `LeaveWaitlistButton` for eligible withdrawals. Offer roster and listing edit actions to eligible viewers in management lists. | `LotteryRepository`, `LotteryWaitlistScreen`, `EditLotteryScreen` |

### LotteryWaitlistScreen

The guarded roster entry checks who may see or contact a lottery’s entrants.

| Responsibilities | Collaborators |
| --- | --- |
| Show the roster and its contact details to an admin or an owner of a participating campsite. Show access, load failure, or unavailable messages when appropriate. | `LotteryWaitlistRoute`, `UserRepository`, `WaitlistScreen` |
| Enable owners to send notices before the draw and admins to send from an eligible roster. Show active winner conversation links when the route supplies the owner’s reservations. | `NotificationRepository`, `ReservationRepository`, `WaitlistScreen`, `ConversationScreen` |

### WaitlistScreen

The roster renders the participant data and actions supplied by the guarded entry.

| Responsibilities | Collaborators |
| --- | --- |
| Show participating campsites, waitlist counts, participant names, and contact details when supplied. Indicate winners and missing profiles. | `LotteryWaitlistScreen`, `Lottery`, `User` |
| Let an eligible sender select one entrant and compose a waitlist notification. Open a winner’s conversation when an active reservation is available. | `WaitlistNotificationDialog`, `LotteryWaitlistRoute`, `ConversationScreen` |

### CreateLotteryScreen

The first creation stage collects the lottery listing.

| Responsibilities | Collaborators |
| --- | --- |
| Let an owner or admin choose a primary campsite and optional additional eligible campsites. Collect the winner count, waitlist capacity, and registration times. | `CreateLotteryFlow`, `CreateLotteryController`, `LotteryDateTimeFields` |
| Show validation feedback and let the controller advance to booking periods when the draft passes validation. | `CreateLotteryController`, `PickBookingPeriodsScreen` |

### PickBookingPeriodsScreen

The second creation stage sets the lottery’s booking windows.

| Responsibilities | Collaborators |
| --- | --- |
| Summarize the participating campsites, winner count, and registration deadline. Collect a default booking window and optional campsite-specific windows. | `CreateLotteryFlow`, `BookingPeriodFields` |
| Submit the completed draft, display progress and validation or save errors, and allow Back while the save is idle. | `CreateLotteryController`, `LotteryRepository` |

### EditLotteryScreen

The listing editor works with an existing lottery and its booking schedule.

| Responsibilities | Collaborators |
| --- | --- |
| Prefill registration dates, winner count, and waitlist capacity for an eligible listing. Show access, schedule loading, or missing schedule states. | `EditLotteryRoute`, `Lottery`, `LotteryDateTimeFields`, `BookingScheduleRepository` |
| Request the update through the route when the schedule is available. Return on success or show the save error. | `LotteryRepository`, `LotteryInformationScreen` |

## Reservations and booking periods

### ReservationMenuScreen

The menu opens a reservation category in either personal or admin mode.

| Responsibilities | Collaborators |
| --- | --- |
| Open Current, Past, or Cancelled. The Cancelled category also includes rejected and declined reservations. | `ReservationCategory`, `ReservationScreen`, `NavController` |
| In admin mode, provide a separate entry to manage booking periods. | `ManageBookingPeriodsScreen`, `CampsiteApp` |

### ReservationScreen

The reservation list shows invitations and stays appropriate to the selected category and viewer.

| Responsibilities | Collaborators |
| --- | --- |
| Subscribe to the entrant, owner, or admin reservation view. Display status, dates, loading, saved-data, empty and error states, and provide retry on load failure. | `ReservationRepository`, `ReservationCategory`, `Reservation` |
| Offer eligible booking, decline, cancellation, and rebooking actions. Show owner or admin management actions for reservations they can manage, and let admins edit stay times. | `ReserveDialog`, `ReservationRepository`, `EditReservationTimeDialog` |
| Open a conversation for an active reservation participant, expose Rate and review on the entrant’s confirmed reservation, and open booking-period management for owners. | `ConversationScreen`, `CampsiteReviewPage`, `ManageBookingPeriodsScreen` |

### ReserveDialog

Lottery winners use the booking dialog to select a stay.

| Responsibilities | Collaborators |
| --- | --- |
| Let the entrant choose an eligible campsite and the first and last nights. Show availability and flag ranges that include an unavailable night. | `ReservationScreen`, `BookingScheduleRepository`, `BookingSchedule` |
| Show campsite rules and policy links, require acceptance before confirming, and show a failed reservation attempt in the dialog. | `Campsite`, `ReservationRepository` |

### ManageBookingPeriodsScreen

This full screen manages the default and optional per-campsite windows for a lottery.

| Responsibilities | Collaborators |
| --- | --- |
| Let an admin select a lottery, or let a campsite owner select one if they own all participating campsites. Load the selected schedule and show retry on load failure. | `ReservationMenuScreen`, `ReservationScreen`, `LotteryRepository`, `BookingScheduleRepository` |
| Edit and save booking windows, applying the owner’s registration-close constraint and displaying the applicable validation or save messages. | `BookingPeriodFields`, `LotteryRepository`, `AlbertaTime` |

## Notifications and messages

### NotificationsScreen

The inbox presents notifications and, for eligible profiles, sent waitlist history.

| Responsibilities | Collaborators |
| --- | --- |
| Show received system, waitlist, and message notifications even when device alerts are disabled. Offer to open a conversation when the item links to a reservation. | `NotificationsRoute`, `LotteryNotificationInbox`, `ConversationScreen` |
| For owners and admins, group sent waitlist notices by recipient and link to the relevant lottery list to start a new notice. Show loading, saved-data, empty, or error feedback. | `SentNotificationHistory`, `NotificationRepository`, `LotteryInformationScreen` |
| Use the route’s Back action to return to the dashboard or, if the profile is missing, to Welcome. | `NotificationsRoute`, `MainScreen`, `HomeScreen` |

### NotificationLogScreen

The dashboard’s notification log is available to admins.

| Responsibilities | Collaborators |
| --- | --- |
| Subscribe to recent notification records while the screen is active and remove the listener on exit. Display an access message, loading, empty, or retry state as appropriate. | `NotificationRepository`, `MainScreen` |
| Show each notification’s title, message, recipient, time, and read status. | `AppNotification`, `User`, `AlbertaTime` |

### ConversationListScreen

The message list summarizes the current viewer’s reservation threads.

| Responsibilities | Collaborators |
| --- | --- |
| Group messages by reservation and show the other participant’s name and photo, latest message preview, and unread indicator. | `MessageRepository`, `Message`, `User` |
| Open a conversation and offer admins a shortcut to the owner message log. | `ConversationScreen`, `MessageLogScreen`, `NavController` |

### ConversationScreen

The conversation is scoped to one reservation.

| Responsibilities | Collaborators |
| --- | --- |
| Listen to messages and reservation context while open. Display the other participant and campsite information, and mark incoming unread messages as read. | `MessageRepository`, `ReservationRepository`, `BookingScheduleRepository`, `LotteryRepository` |
| Let a participant draft and send a message. Keep the draft available when sending fails and adapt the composer to shorter screens. | `MessageRepository`, `Reservation`, `AdaptiveContent` |

### MessageLogScreen

The owner message log shows admin viewers the messages sent from campsite owners to entrants.

| Responsibilities | Collaborators |
| --- | --- |
| Listen to owner messages through the repository and show an access message or empty state as appropriate. | `ConversationListScreen`, `MessageRepository` |
| Display the sender, recipient, campsite, text, and timestamp for each message. | `Message`, `User`, `AlbertaTime` |

## Shared date and time controls

### BookingPeriodFields

The booking forms share the default and per-campsite fields.

| Responsibilities | Collaborators |
| --- | --- |
| Show the default start and end and reveal separate campsite fields when requested. Use the caller’s date and time controls for each field. | `PickBookingPeriodsScreen`, `ManageBookingPeriodsScreen`, `LotteryDateTimeFields` |

### LotteryDateTimeFields

The lottery forms edit the date and time of a single value independently.

| Responsibilities | Collaborators |
| --- | --- |
| Preserve the time when the user changes the date, and preserve the date when they change the time. | `CreateLotteryScreen`, `EditLotteryScreen`, `BookingPeriodFields` |
| Use the adaptive pickers to switch to text input when display size or text scaling calls for it. | `AdaptiveDatePickerDialog`, `AdaptiveTimePickerDialog` |

The owned-campsite list also uses `AdaptiveDatePickerDialog`. Both adaptive pickers use text input on smaller windows or with larger fonts.
