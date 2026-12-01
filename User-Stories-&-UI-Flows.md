## Overview

These walkthroughs show how to use Fidget and build on the team’s [user story mock-ups](https://github.com/CMPUT301-fidget-Lab4/CMPUT301F26fidget/wiki/Some-User-Stories-Mock%E2%80%90ups) and [halfway storyboard](https://github.com/CMPUT301-fidget-Lab4/CMPUT301F26fidget/wiki/Storyboard-Halfway).

## User Story Index

Wiki workflow IDs identify the walkthroughs. The course story column lists the requirements illustrated by each set of screenshots.

| Wiki workflow | Role | Course stories shown |
| --- | --- | --- |
| [US-01 Create a profile](#us-01-create-a-profile) | New user | — |
| [US-02 Find a campsite](#us-02-find-a-campsite) | Entrant | 01.01.01, 01.01.02, 01.01.03, 01.01.05 |
| [US-03 Join a lottery waitlist](#us-03-join-a-lottery-waitlist) | Entrant | 01.01.06, 01.02.01 |
| [US-04 Book a campsite after winning a lottery](#us-04-book-a-campsite-after-winning-a-lottery) | Entrant | 01.03.01, 01.04.01, 01.05.01, 02.11.01 |
| [US-05 Cancel an upcoming reservation](#us-05-cancel-an-upcoming-reservation) | Entrant | 01.06.01, 01.07.01 |
| [US-06 Register a campsite](#us-06-register-a-campsite) | Campsite owner | 02.01.01, 02.01.02, 02.03.01 |
| [US-07 Scan a campsite QR code](#us-07-scan-a-campsite-qr-code) | Entrant | 01.12.01 |
| [US-08 Create a lottery and invite a co-host](#us-08-create-a-lottery-and-invite-a-co-host) | Campsite owner | 02.04.01, 02.04.03, 02.04.04, 02.04.05, 02.04.07 |
| [US-09 Review admin moderation and logs](#us-09-review-admin-moderation-and-logs) | Admin | 03.05.01, 03.08.01, 03.12.01 |
| [US-10 Send a waitlist announcement](#us-10-send-a-waitlist-announcement) | Campsite owner | 02.09.01, 02.10.01, 02.10.02 |
| [US-11 Edit an entrant profile](#us-11-edit-an-entrant-profile) | Entrant | 01.07.03 |

## User Stories and Visual Workflows

### US-01 Create a profile

As a new user, I want to create a profile so I can use the dashboard for my role.

1. Tap **Sign up** on the welcome screen.
2. Choose **Entrant** or **Campsite Owner** and enter your name, email, and phone number.
3. Tap **Create account**. If you’re signing up as an entrant without a photo, tap **Continue** on the photo prompt.
4. On a fresh install with Android 13 or later, Android asks whether the app can send device notifications once your profile loads. Choose **Allow** or **Don’t allow**. Either choice lets you continue to the dashboard.

![Welcome screen, entrant signup, the Android notification permission prompt with Allow and Don’t allow, and the dashboard](./assets/user-flows/us-01-create-profile.png)

### US-02 Find a campsite

As an entrant, I want to narrow the catalogue and open a listing so I can check whether it suits my group.

1. Open **Search for campsites**. Use the **Campsites** menu when the dashboard groups those actions.
2. Enter a term in **Search campsites**, or use **Filters** to narrow results by location, dates, or capacity. The example applies a Canmore location filter and a minimum capacity of four.
3. Open a result from **List**, or switch to **Map**, select a pin, and tap **View campsite**.
4. Check the listing’s location, capacity, and amenities. Ratings appear when campers have rated the site.

Owners and admins can also open **View my campsites**, which applies the same search controls to their own listings.

![Campsite filters, search results, a selected map pin, and the campsite details](./assets/user-flows/us-02-find-campsite.png)

### US-03 Join a lottery waitlist

As an entrant, I want to join an active waitlist so I can be included in the draw.

1. Open an eligible campsite listing and tap **Join Waitlist**.
2. Check that the listing shows **You are on the waitlist.**
3. Open **My joined lotteries** from the dashboard to revisit the lottery in **Lotteries I've joined**.

If your plans change while the waitlist is open, tap **Leave waitlist** on the campsite details.

![Campsite details before joining, waitlist membership status, and the entrant’s joined lotteries](./assets/user-flows/us-03-join-waitlist.png)

### US-04 Book a campsite after winning a lottery

As a selected entrant, I want to choose an available stay so I can confirm a reservation for my group.

1. Open **My Reservations** and then **Current reservations**.
2. Tap **Reserve** on the winning invitation.
3. Choose a campsite and the first night. For a longer stay, choose the last night as well. Acknowledge the campsite rules and tap **Confirm**.
4. Review **Reservation booked!** and tap **OK**. The booking appears under **Active**.

If the remaining dates are unsuitable, use **Decline** on the invitation.

![Winning invitation, campsite and date selection, and the booking confirmation](./assets/user-flows/us-04-book-reservation.png)

### US-05 Cancel an upcoming reservation

As an entrant, I want to cancel a stay I can no longer use so the booking is removed from my active reservations.

1. Open **My Reservations** and then **Current reservations**.
2. Find the booking and tap **Cancel**.
3. Acknowledge **Reservation cancelled**. The dialog reports that a notification was sent. Visit **Cancelled reservations** to see the updated booking.

![Upcoming reservation, cancellation result, and the cancelled reservation list](./assets/user-flows/us-05-cancel-reservation.png)

### US-06 Register a campsite

As a campsite owner, I want to register a campsite so entrants can find the listing and I can manage it.

1. Open **Campsites**, then **View my campsites** and **Register a new campsite**.
2. Enter a unique name, a complete street address, the maximum occupancy, and the listing details. The app uses the address to locate the campsite on the map. Add rules, tags, or a promotional photo as applicable.
3. Tap **Register Campsite** and look for the saved listing in **View my campsites**. Clear any filters that hide it. Open the listing to find its **Campsite QR code**.

![Owned campsite search, the registration form, and the new campsite in the owned list](./assets/user-flows/us-06-register-campsite.png)

### US-07 Scan a campsite QR code

As an entrant, I want to scan a promotional QR code so I can open the advertised campsite from the dashboard.

1. Tap **Scan campsite QR code** and grant camera access if prompted.
2. Position the campsite’s QR code inside the frame.
3. The matching campsite details open. If an active lottery is open to you, follow [US-03](#us-03-join-a-lottery-waitlist) to join.

![The campsite’s QR code, entrant dashboard, camera scanner, and example destination](./assets/user-flows/us-07-scan-campsite-qr.png)

The scanner and example destination were captured separately. The Android test verifies navigation after receiving a valid scan result. [QR navigation test](https://github.com/CMPUT301-fidget-Lab4/CMPUT301F26fidget/blob/eb9c7b5c606648075b45ae514e7ac18d7a70c877/android_files/app/src/androidTest/java/com/example/myapplication/lottery/LotteryInformationScreenTests.kt#L194)

### US-08 Create a lottery and invite a co-host

As a campsite owner, I want to invite another owner’s campsite into my lottery so entrants can have more campsite options.

1. Open **Lotteries**, then **Create Lottery**. Select your **Primary campsite** and turn on **Allow other owners to add campsites**.
2. Select an eligible campsite under **Available to invite**. Set the registration window and number of winners. Use **Waitlist capacity** to set an optional cap, or leave it at zero for an unlimited waitlist. Choose **Next: Pick Booking Periods**.
3. Set the stay dates and tap **Create Lottery** to send the invitation.

![Co-host selection, registration and booking settings, and the newly created lottery](./assets/user-flows/us-08-create-cohost-lottery.png)

The screenshots follow the host through lottery creation. The invitation was pending at the end of the walkthrough. To complete the cross-owner lottery in **02.04.08**, the invited owner opens **Notifications**, taps **Accept**, and chooses **Confirm dates and accept** to add their campsite.

### US-09 Review admin moderation and logs

As an admin, I want to find profiles, images, and moderation records so I can investigate reported issues.

1. Open **Admin**, then **View Profiles**. Use the entrant or campsite owner filters to locate a profile, or choose **Browse Profile Images** to review uploaded profile pictures.
2. To review listings and their images, use **Campsites** and **Search for campsites**. The catalogue includes **Browse Campsite Images** for admins.
3. Return to **Admin** and open **Review notification logs** to review system notifications and announcements campsite owners sent to entrants on their waitlists. Each entry shows the recipient, time, and read status.
4. To review messages campsite owners sent to entrants about their reservations, open **View Messages** and tap **Owner message log**.

![Admin menu, profile moderation screen, notification log with system and waitlist updates, and owner reservation message log](./assets/user-flows/us-09-review-admin.png)

The admin screenshots use fictional records and the updated Firestore rules from the notification-log fix. [Rules revision `8c15f21`](https://github.com/CMPUT301-fidget-Lab4/CMPUT301F26fidget/commit/8c15f21a546c820544b28e08ab874dbf9b254176)

### US-10 Send a waitlist announcement

As a campsite owner, I want to send an update to someone on my lottery waitlist and find it again later.

1. Open **Lotteries → My campsite lotteries**, then tap **View waitlist** for an open lottery.
2. Select an entrant and tap **Send Notification**. Enter your update in **Message** and tap **Send**.
3. Check that the waitlist confirms the notification was sent to the selected entrant.
4. Return to the dashboard, open **Notifications**, and select **Sent** to see the announcement in your history.

![Lottery waitlist, notification composer, send confirmation, and the owner’s Sent history](./assets/user-flows/us-10-send-waitlist-announcement.png)

### US-11 Edit an entrant profile

As an entrant, I want to keep my contact details current so a campsite owner can reach me.

1. Open **Profile** from the dashboard.
2. Tap **Edit Profile** and update your name, email, or phone number. Tap **Save Changes**.
3. Reopen **Profile** to check the saved details. The example changes the phone number.

![Entrant profile before editing, the updated phone number in the edit form, and the saved profile](./assets/user-flows/us-11-edit-entrant-profile.png)

## CMPUT 301 Course Story Summary

This section summarizes the assignment requirements by role. See the workflow index for the stories illustrated in the screenshots.

| Role | Course story IDs | What the course brief covers |
| --- | --- | --- |
| Entrant | 01.01.01–01.01.05, 01.12.01 | Search and filter by location, dates, and guest count. Review matching listings with name, location, capacity, and rating. Open the details from search or a QR code. |
| Entrant | 01.01.06, 01.02.01–01.02.02, 01.03.01–01.03.02 | Join an active lottery’s waitlist from campsite details, leave the waitlist, and receive a win or loss notification. |
| Entrant | 01.04.01–01.04.03, 01.05.01–01.05.02 | After winning, see available dates, choose a campsite and dates for a multi-site lottery, or decline. Get confirmation and receive reservation details by notification or CSV. |
| Entrant | 01.06.01–01.06.02, 01.07.01–01.07.02 | View active and past reservations, cancel a stay, and receive cancellation confirmation by notification or CSV. |
| Entrant | 01.07.03, 01.08.01–01.08.02, 01.09.01, 01.10.01, 01.11.01 | Edit contact details, delete a profile, and manage a profile image. Use device-based identification, opt out of notifications, and read app policy and guidelines. |
| Entrant | 01.13.01–01.13.02, 01.14.01 | Rate or review a campsite and contact the owner about a reservation. |
| Campsite owner | 02.01.01–02.01.04, 02.02.01, 02.03.01 | Register, edit, and view campsite details, including amenities, capacity, map location, tags, and an optional image. Get a generated QR code for the listing and browse owned campsites. |
| Campsite owner | 02.04.01–02.04.05 | List one or multiple campsites in a lottery. Set registration dates, booking dates, and the number of winners. |
| Campsite owner | 02.04.06–02.04.08, 02.05.01 | Edit lotteries, set an optional waitlist cap, and run a lottery across owners’ campsites. The app draws winners after registration closes. |
| Campsite owner | 02.06.01, 02.07.01–02.07.03, 02.08.01, 02.11.01 | Track booked dates and reservation states, reject a reservation, and require agreement to campsite rules. |
| Campsite owner | 02.09.01, 02.10.01–02.10.02, 02.12.01 | View waitlisted entrants, send announcements to them, review sent notifications, and message an entrant who reserved the campsite. |
| Admin | 03.01.01–03.06.01 | Browse and remove campsites, user profiles, and uploaded images. |
| Admin | 03.07.01, 03.09.01–03.10.01 | Remove campsite owners, ratings, or reviews that violate app policy. |
| Admin | 03.08.01 | Review the app’s notification logs. |
| Admin | 03.11.01 | Use the admin profile as an entrant, a campsite owner, or both. |
| Admin | 03.12.01 | Review messages campsite owners sent to entrants who reserved their campsite. |

[University of Alberta CMPUT 301 project problem description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html)
