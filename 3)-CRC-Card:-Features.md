## Overview

These cards describe app startup, navigation, and the models and repositories behind each feature.

## Table of contents

- [Application startup](#application-startup)
- [Navigation and feature coordination](#navigation-and-feature-coordination)
- [State management](#state-management)
- [Profiles](#profiles)
- [Campsites](#campsites)
- [Lotteries](#lotteries)
- [Booking schedules and reservations](#booking-schedules-and-reservations)
- [Notifications](#notifications)
- [Messages](#messages)
- [Ratings and reviews](#ratings-and-reviews)
- [Firestore records](#firestore-records)

## Application startup

Android creates `MyApplication` for the process, then opens `MainActivity` from the launcher.

### MainActivity

The launcher activity starts the session setup and mounts the Compose app when the repositories are ready.

| Responsibilities | Collaborators |
| --- | --- |
| Enable edge-to-edge display and start app setup from `onCreate`. | `AppSetup`, Android `ComponentActivity` |
| Pass the resolved profile ID, current user state, profile actions, and feature repositories to the navigation host. | `AppRepositories`, `UserRepository`, `CampsiteApp` |

### AppSetup

Prepares the Firebase session before opening the navigation host.

| Responsibilities | Collaborators |
| --- | --- |
| Reuse the Firebase sign-in or sign in anonymously. Look up the linked profile ID, or use the Firebase UID if there is no link. | Firebase Authentication, Cloud Firestore |
| Show startup progress and a retry action if session resolution fails. Give the activity the repositories after resolution succeeds. | `MainActivity`, `AppRepositories`, `LotteryNotificationViewModel` |
| Request Android notification permission on supported versions when the activity is resumed and the profile has loaded. | `UserRepository`, `AuthState`, Android permission launcher |

### RepositoryLifecycle

Runs lottery and notification work while the activity is started.

| Responsibilities | Collaborators |
| --- | --- |
| Schedule due-draw checks from the current lottery data and active campsite flags. Retry failed checks and refresh lottery references when profiles change. | `LotteryRepository`, `CampsiteRepository`, `UserRepository` |
| Process pending lottery results and observe the current profile's inbox. Enable the lottery presenter according to the profile's alert preference and handle message alerts separately. | `NotificationRepository`, `AndroidLotteryNotificationPresenter`, `UserRepository` |
| Close the activity-owned campsite and profile listeners when the activity is destroyed. | `CampsiteRepository`, `UserRepository`, Android lifecycle |

## Navigation and feature coordination

### CampsiteApp

This composable owns the root navigation graph and starts at the welcome screen.

| Responsibilities | Collaborators |
| --- | --- |
| Create the navigation controller and register welcome, signup, dashboard, and feature destinations. Supply each route with the profile, data, and callbacks it needs. | Compose `NavHost`, `HomeScreen`, `Signup`, `MainScreen` |
| Give the campsite catalog, owned catalog, and direct details and review destinations access to the shared campsite flow. Delegate lottery and notification actions to their route composables. | `CampsiteRoute`, `LotteryInformationRoute`, `EditLotteryRoute`, `LotteryWaitlistRoute`, `NotificationsRoute` |
| Route reservations by category, check admin-only reservation and booking routes, and open conversations by reservation ID. | `ReservationMenuScreen`, `ReservationScreen`, `ConversationScreen` |

### CampsiteController

Connects the campsite flow to the data and actions used by the catalog, forms, and details.

| Responsibilities | Collaborators |
| --- | --- |
| Supply the full or owned catalog and booking availability. Resolve a selected campsite by name and expose its current lottery. | `CampsiteRoute`, `CampsiteRepository`, `LotteryRepository`, `User` |
| Check registration or edit access, validate form input, resolve a new address, and await the campsite write. | `AddressGeocoder`, `CampsiteRepository` |
| Coordinate waitlist actions and reconcile local progress with the saved state. Connect the feedback view to rating, review, and eligibility operations. | `LotteryRepository`, `FeedbackRepository`, `CampsiteFeedbackSection` |

### CreateLotteryController

Coordinates validation and submission for a new lottery.

| Responsibilities | Collaborators |
| --- | --- |
| Ask the repository for eligible campsite choices and validate the listing and booking fields before submission. | `LotteryRepository`, `CreateLotteryFlow` |
| Convert validated values, submit the create request, and prevent duplicate submissions while the write is pending. | `Registration`, `BookingSchedule.Booking`, `LotteryRepository` |
| Expose submission progress and report the result under the submitted lottery ID. | `CreateLotteryFlow`, `StateFlow` |

### CreateLotteryFlow

This composable coordinates the listing and booking steps with one saved draft.

| Responsibilities | Collaborators |
| --- | --- |
| Preserve the lottery ID and draft across the two steps. Open booking periods after validation and handle Back within the flow. | `CreateLotteryScreen`, `PickBookingPeriodsScreen`, `CreateLotteryController` |
| Submit both steps together. Keep the form open during the write, surface errors, and return through the caller's Back action on success. | `CreateLotteryController`, `CreateLotteryRoute` |

## State management

### LotteryNotificationViewModel

Keeps notification state available when Android recreates the activity.

| Responsibilities | Collaborators |
| --- | --- |
| Retain the `NotificationRepository` instance across activity recreation so the replacement activity can reuse its inbox and in-memory delivery tracking. | `AppSetup`, Android `ViewModelProvider`, `NotificationRepository` |

### NotificationPreviews

Tracks which received items should still appear in the dashboard preview.

| Responsibilities | Collaborators |
| --- | --- |
| Filter the current profile's inbox against locally stored seen IDs and supply unseen items to the dashboard. | `LotteryNotificationInbox`, `CampsiteApp`, `MainScreen` |
| Store seen IDs per profile when the Received tab is open and the route is resumed. Firestore delivery acknowledgments are handled by `NotificationRepository`. | `NotificationsRoute`, Android `SharedPreferences` |

## Profiles

### User

A profile holds the account role, contact details, and references to the user's campsite and lottery activity.

| Responsibilities | Collaborators |
| --- | --- |
| Store the account role, name, email, phone number, and optional profile photo. Use the resolved profile document ID as `deviceID`. | `UserRepository`, `AppSetup` |
| Track owned campsite IDs and joined lotteries. Each `JoinedLottery` stores the lottery ID and the campsite through which the user joined. | `CampsiteRepository`, `LotteryRepository`, `JoinedLottery` |
| Store the user's lottery device-alert preference. | `RepositoryLifecycle`, `NotificationRepository` |

### AuthState

The profile lookup state drives the welcome screen after Firebase Authentication establishes a session.

| Responsibilities | Collaborators |
| --- | --- |
| Represent `Loading`, `NotRegistered`, `LoggedIn(user)`, or `Error` so the welcome screen can show progress, offer sign-up, open the dashboard, or report a lookup failure. | `UserRepository`, `HomeScreen` |

### UserRepository

The repository resolves profiles and their campsite and lottery relationships for the active session.

| Responsibilities | Collaborators |
| --- | --- |
| Observe the `users` collection. Resolve the current profile from server-confirmed snapshots and supplement legacy ownership lists from campsite snapshots in memory. | Firestore, `User`, `AuthState`, `CampsiteRepository` |
| Create and look up profiles. Update only changed editable fields and remove the saved photo field when the user clears it. | `Signup`, `ProfileScreen`, `User` |
| Discover related records on the server and reread them in a transaction before applying profile deletion and cleanup. | `ProfileDeletionPlan`, `ProfileScreen`, `AdminProfilesView` |
| Resolve joined lotteries and role-appropriate waitlists from the loaded profiles and lottery records. | `LotteryRepository`, `LotteryInformationScreen`, `LotteryWaitlistScreen` |

### ProfileDeletionPlan

This object works out the record changes for profile deletion.

| Responsibilities | Collaborators |
| --- | --- |
| Identify affected records and relationships, including owned campsites, lottery copies, booking schedules, reservations, messages, feedback, and pending draw results. | `UserRepository` |
| Calculate updates, deletions, and notices for remaining participants. The repository checks the discovered scope and applies the plan in the cleanup transaction. | `UserRepository`, `AppNotification` |

## Campsites

### Campsite

A campsite listing combines its saved details with lottery and schedule data for the catalogue.

| Responsibilities | Collaborators |
| --- | --- |
| Hold the name, owner profile ID, location, description, occupancy, tags, photo, terms and conditions, current lottery flag, and rating aggregates. | `CampsiteLocation`, `CampsiteRepository`, `FeedbackRepository` |
| Expose the associated lotteries and booking schedules that the repository attaches in memory. | `Lottery`, `BookingSchedule`, `CampsiteRepository` |

### CampsiteLocation

The location pairs an address with optional Firestore coordinates.

| Responsibilities | Collaborators |
| --- | --- |
| Hold the address and `GeoPoint`. Convert supplied latitude and longitude into a location copy and report whether it has coordinates. | `Campsite`, `Coordinates`, `CampsiteController` |

### AndroidAddressGeocoder

The Android adapter resolves addresses for campsite registration and editing.

| Responsibilities | Collaborators |
| --- | --- |
| Implement `AddressGeocoder` with Android's `Geocoder`. Return coordinates for a resolved address or an empty result when the lookup fails or is unavailable. | `AddressGeocoder`, `Coordinates`, Android `Geocoder` |
| Use the callback API on Android 13 and later and a background blocking lookup on older versions. | `CampsiteController`, `CampsiteRoute` |

### CampsiteRepository

The repository maintains the live campsite catalogue and adds its related lotteries and booking schedules.

| Responsibilities | Collaborators |
| --- | --- |
| Listen to campsite documents, index them by name, and pass campsite ownership back to the profile repository. | Firestore, `Campsite`, `UserRepository` |
| Attach lotteries and schedules from their live catalogues and expose schedule refresh status for availability filters. | `LotteryRepository`, `BookingScheduleRepository`, `CampsiteController` |
| Create a listing with its owner's `campsiteIds` update. On deletion, remove the ID from the owner profile when it exists. Check occupancy reductions against existing lottery and booking data before saving. | `User`, `LotteryRepository`, `CampsiteController` |

## Lotteries

### Lottery

One lottery can cover multiple campsites while sharing one waitlist and draw.

| Responsibilities | Collaborators |
| --- | --- |
| Hold the lottery, owner, and creator IDs, participating campsites, registration window, requested winner count, and waitlist capacity. | `Campsite`, `Registration`, `LotteryRepository` |
| Track entrant IDs, resolved profiles when available, winners, and whether the draw has finished. | `User`, `LotteryRepository` |
| Carry a `BookingScheduleReference` to the stay schedule. The repository uses the lottery ID when older records omit a schedule reference. | `BookingScheduleReference`, `BookingScheduleRepository` |

### Registration

The registration window governs when entrants may join a lottery.

| Responsibilities | Collaborators |
| --- | --- |
| Store the opening and closing times in Alberta local time. Allow entry from the opening instant until the closing instant. | `Lottery`, `LotteryRepository`, `AlbertaTime` |

### LotteryRepository

The repository manages listing copies, waitlist membership, booking windows, and draws.

| Responsibilities | Collaborators |
| --- | --- |
| Observe the `lottery` collection group and resolve current and historical copies into a catalogue keyed by lottery ID. Attach loaded campsites and user profiles to those records. | Firestore, `Lottery`, `CampsiteRepository`, `UserRepository` |
| Validate listing changes, ownership, registration dates, capacity, and stay windows. Create shared listings and schedules, archive replaced drawn copies, and check for schedule conflicts. | `CreateLotteryController`, `Campsite`, `BookingScheduleRepository` |
| Join or leave a waitlist by updating the participating campsite copies and the user's `joinedLotteries` in one transaction. | `User`, `JoinedLottery`, `CampsiteController` |
| Draw a shared lottery after registration closes. Commit winners, cleared campsite lottery flags, invitations, and pending result delivery work together. | `RepositoryLifecycle`, `Reservation`, `NotificationRepository` |

## Booking schedules and reservations

### BookingSchedule

A schedule holds the default stay window, campsite overrides, and confirmed bookings for one lottery.

| Responsibilities | Collaborators |
| --- | --- |
| Supply the stay window for a campsite and calculate available or booked nights. | `Lottery`, `Campsite`, `BookingScheduleRepository` |
| Check the full date range, daily capacity, and the one-booking-per-entrant rule before adding a stay. Release or update the booking as the reservation changes. | `Reservation`, `ReservationRepository`, `AlbertaTime` |

### BookingScheduleRepository

The repository reads schedule documents and converts their stored date and booking fields to the domain model.

| Responsibilities | Collaborators |
| --- | --- |
| Read by lottery ID and map ISO date strings, campsite overrides, and booking rows to and from `BookingSchedule`. | Firestore, `LotteryRepository`, `ReservationRepository` |
| Observe schedules with snapshot metadata and provide a catalogue indexed by campsite, including refresh, cache, and error state. | `CampsiteRepository`, `CampsiteController` |

### Reservation

A reservation links a winner's invitation or stay to its lottery, owner, entrant, and selected campsite.

| Responsibilities | Collaborators |
| --- | --- |
| Carry the identifiers, dates, and status for an invited, reserved, declined, cancelled, or rejected reservation. | `Lottery`, `User`, `Campsite`, `ReservationRepository` |
| Apply status transitions and determine which reservations are active, past, or eligible for booking dates. Update the associated booking when the transition changes a stay. | `BookingSchedule`, `AlbertaTime`, `ReservationRepository` |

### ReservationRepository

The repository keeps reservation views current and commits changes against the latest saved reservation and schedule.

| Responsibilities | Collaborators |
| --- | --- |
| Listen by reservation document ID or entrant ID, by owner or entrant for owner views, and across the collection for the admin view. Report cached data and read errors to the listing UI. | Firestore, `ReservationScreen`, `ConversationScreen` |
| Commit bookings, declines, cancellations, rejections, reinstatements, and admin rescheduling. Update the schedule in the same transaction when a stay changes. | `Reservation`, `BookingScheduleRepository` |
| Check current campsite capacity and related schedules for booking changes. Send entrant confirmation or cancellation notices after the reservation commits. | `Campsite`, `BookingSchedule`, `NotificationRepository` |

### AlbertaTime

A fixed UTC−06:00 offset keeps date comparisons consistent across supported Android devices.

| Responsibilities | Collaborators |
| --- | --- |
| Supply the offset used for registration deadlines, booking dates, and feedback eligibility. | `Registration`, `BookingSchedule`, `Reservation`, `FeedbackEligibility` |

## Notifications

### AppNotification

A shared inbox entry represents a system, waitlist, or reservation-message alert.

| Responsibilities | Collaborators |
| --- | --- |
| Carry the recipient, alert type and text, timestamp, and device-delivery acknowledgment. Include a conversation target or campsite label when the source supplies one. | `NotificationRepository`, `LotteryNotificationInbox` |
| Supply the title associated with the notification type. | `AndroidLotteryNotificationPresenter`, `NotificationsScreen` |

### LotteryNotificationInbox

The inbox holds notifications for one active profile.

| Responsibilities | Collaborators |
| --- | --- |
| Expose the profile ID, merged entries, and loading, cache, and error state so screens can use the current profile's data. | `NotificationRepository`, `NotificationsScreen`, `MainScreen` |

### SentNotificationHistory

This state contains the waitlist messages sent by the current profile.

| Responsibilities | Collaborators |
| --- | --- |
| Carry saved `SentWaitlistNotification` records with recipient, campsite, text, and sent time, plus the query's loading, cache, and error state. | `NotificationRepository`, `NotificationsRoute`, `NotificationsScreen` |

### NotificationRepository

The repository processes lottery results and serves the inbox, sent waitlist history, and notification log.

| Responsibilities | Collaborators |
| --- | --- |
| Listen for committed results and deliver win or loss notices in bounded transactions. Use stable result IDs and advance the delivery queue in the same transaction as the writes. | Firestore, `LotteryRepository`, `AppNotification` |
| Send a waitlist message with a stable submission ID so the same draft can be retried. Observe sent history by sender after server access is confirmed. | `SentNotificationHistory`, `LotteryWaitlistRoute`, `NotificationsRoute` |
| Merge system, waitlist, and reservation-message listeners filtered by recipient. Provide an admin log of system and waitlist items. | `LotteryNotificationInbox`, `NotificationsScreen`, `NotificationLogScreen` |
| Pass committed unread items to the appropriate device presenter and acknowledge each successful post in Firestore. Keep the in-app inbox available independently of device alerts. | `RepositoryLifecycle`, `AndroidLotteryNotificationPresenter` |

### AndroidLotteryNotificationPresenter

The presenter posts in-app notifications to the Android tray.

| Responsibilities | Collaborators |
| --- | --- |
| Build and post an alert on the lottery-results or reservation-messages channel when the app permission, notification settings, and channel settings allow it. | `AppNotification`, Android `NotificationManager` |
| Report a successful post so the repository can record acknowledgment. | `NotificationRepository`, `RepositoryLifecycle` |

## Messages

### Message

Each chat message belongs to a reservation conversation.

| Responsibilities | Collaborators |
| --- | --- |
| Hold the reservation, lottery, campsite, sender, and recipient IDs along with text, sent time, direction, and read state. | `Reservation`, `User`, `MessageRepository` |
| Validate that the sender belongs to an active reservation and that the text is valid. Identify the other participant and who may acknowledge the message. | `Reservation`, `User`, `MessageRepository` |

### MessageRepository

The repository saves reservation messages and supplies conversation and admin queries.

| Responsibilities | Collaborators |
| --- | --- |
| Reread the active reservation and save the message, reservation's latest message ID, and recipient alert in one transaction. | Firestore, `Reservation`, `Message` |
| Listen by reservation ID for a conversation and by sender and recipient IDs for the personal conversation list. Batch the unread incoming message updates when the recipient opens a conversation. | `ConversationListScreen`, `ConversationScreen` |
| Query messages with `senderIsOwner` set for the admin message log. | `MessageLogScreen` |

## Ratings and reviews

### Rating

One rating represents an entrant's star score for a campsite.

| Responsibilities | Collaborators |
| --- | --- |
| Use a stable campsite-and-entrant ID, validate one to five stars, and track creation and update times. | `Campsite`, `User`, `FeedbackRepository`, `RatingTotals` |

### Review

A written review is stored separately from the star rating.

| Responsibilities | Collaborators |
| --- | --- |
| Use a stable campsite-and-entrant ID, validate trimmed text up to 1,000 characters, and track whether the review was edited. | `User`, `Campsite`, `FeedbackRepository` |
| Carry likes and `ReviewReply` records keyed by profile. A reply stores the text, author role, and server timestamp. | `ReviewReply`, `FeedbackRepository`, `CampsiteFeedbackSection` |

### RatingTotals

The totals keep the campsite's average consistent as ratings change.

| Responsibilities | Collaborators |
| --- | --- |
| Adjust the star sum and count when a rating is added, changed, or removed. Derive the average from those totals. | `Rating`, `Campsite`, `FeedbackRepository` |

### FeedbackEligibility

Feedback opens once an entrant reaches check-in on a reserved stay at that campsite.

| Responsibilities | Collaborators |
| --- | --- |
| Check the reservation status, entrant, campsite, and Alberta check-in time for feedback access. | `Reservation`, `AlbertaTime`, `FeedbackRepository` |

### FeedbackRepository

The repository handles campsite ratings, reviews, reactions, and moderation.

| Responsibilities | Collaborators |
| --- | --- |
| Find matching reserved stays and recheck eligibility in the transaction that saves a rating and optional written review. | Firestore, `FeedbackEligibility`, `Reservation`, `Rating`, `Review` |
| Update the campsite's rating count, star total, and average in the same transaction as a rating change. Let admins edit or remove the rating and text independently. | `Campsite`, `RatingTotals`, `CampsiteFeedbackSection` |
| Listen to ratings and reviews by campsite. Save the viewer's like and allow the campsite owner or an admin to reply. | `CampsiteController`, `ReviewReply`, `CampsiteFeedbackSection` |

## Firestore records

These paths come from the Android source and checked-in Firestore rules.

- **Profiles.** `profileAuth/{uid}` can link a Firebase sign-in to `users/{profileId}`. Profiles store account details, owned campsites, and joined lotteries.
- **Campsites and lotteries.** `campsites/{campsiteName}` stores the listing. Its `lottery` subcollection keeps `current` and `history_{lotteryId}` records. Copies for a shared draw use the same lottery ID.
- **Bookings.** `bookingSchedules/{lotteryId}` holds booking windows and confirmed stays. `reservations/{lotteryId}_{entrantId}` tracks each winner's invitation and reservation status.
- **Messages.** `messages/{messageId}` stores messages by generated ID and links each one to its reservation.
- **Notifications.** The inbox reads from `notifications/system/items`, `notifications/waitlist/items`, and `notifications/messages/items`. Lottery results queue at `notifications/system/pendingDraws/{lotteryId}`.
- **Feedback.** `ratings/{campsiteId}_{entrantId}` and `reviews/{campsiteId}_{entrantId}` store an entrant's rating and optional review for a campsite.
