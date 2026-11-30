## Overview

This page follows six tasks in the Fidget Campsite Reservation System app.

## User Roles

| Role or entry state | What they can do in these workflows |
| --- | --- |
| New user | Create an entrant or campsite owner profile on first use. |
| Entrant | Browse campsites, join an eligible lottery waitlist, and book or cancel their own reservation. |
| Campsite Owner | Search the full catalogue or their own listings, register campsites, and manage their listings. |
| Admin | Search the full catalogue or their own listings and use the administrative destinations for profiles, campsites, lotteries, reservations, and notification logs. Admin access requires a provisioned profile under the checked-in Firestore rules. |

## User Story Index

| Workflow ID | User story | Role or entry state | Related functionality | Workflow |
| --- | --- | --- | --- | --- |
| US-01 | Create a profile | New user | First launch, profile registration, dashboard | [View workflow](#us-01-create-a-profile) |
| US-02 | Find a campsite | Entrant | Search, filters, list and map, campsite details | [View workflow](#us-02-find-a-campsite) |
| US-03 | Join a lottery waitlist | Entrant | Lottery eligibility, waitlist membership | [View workflow](#us-03-join-a-lottery-waitlist) |
| US-04 | Book a campsite after winning a lottery | Entrant | Invitation, available nights, reservation confirmation | [View workflow](#us-04-book-a-campsite-after-winning-a-lottery) |
| US-05 | Cancel an upcoming reservation | Entrant | Current and cancelled reservations | [View workflow](#us-05-cancel-an-upcoming-reservation) |
| US-06 | Register a campsite | Campsite Owner | Owned campsites, registration form | [View workflow](#us-06-register-a-campsite) |

## User Stories and Visual Workflows

### US-01 Create a profile

**As a** new user,  
**I want to** create an entrant or campsite owner profile,  
**So that** I can access the dashboard for my role.

1. Tap **Sign up** on the welcome screen.
2. Choose **Entrant** or **Campsite Owner** and enter your name, email, and phone number.
3. Tap **Create account**. The app displays the role’s dashboard when the profile is available.

<img src="./assets/user-flows/us-01-create-profile.svg" alt="US-01. Open Sign up on the welcome screen, submit profile details, and reach the dashboard.">

**Expected outcome** — The user can use the dashboard with their new profile.

### US-02 Find a campsite

**As an** entrant,  
**I want to** search campsite listings and open one,  
**So that** I can check whether it suits my group.

1. Tap **Search for campsites**.
2. Enter a term in **Search campsites** or use **Filters** to narrow the results.
3. In **List**, tap a campsite in the results. To use the map, tap **Map**, select a campsite pin, then tap **View campsite**.
4. Review the campsite’s location, capacity, amenities, and any listed rules.

Entrants, Campsite Owners, and Admins can use **Search for campsites** to search the full catalogue. Campsite Owners and Admins can use the same controls in **View my campsites** to search their own listings.

<img src="./assets/user-flows/us-02-find-campsite.svg" alt="US-02. Switch from the campsite results list to Map, select a pin, and open the campsite details.">

**Expected outcome** — The entrant reaches the details for the selected campsite.

### US-03 Join a lottery waitlist

**As an** entrant,  
**I want to** join an open lottery waitlist,  
**So that** I can take part in the campsite’s draw.

1. Open the campsite details from the search results.
2. Tap **Join Waitlist**.
3. Check the **You are on the waitlist.** status. To revisit the lottery, open **My joined lotteries** from the dashboard. For entrants, the screen is titled **Lotteries I've joined**.

<img src="./assets/user-flows/us-03-join-waitlist.svg" alt="US-03. Open an eligible campsite’s lottery, join its waitlist, and verify membership.">

**Expected outcome** — The entrant has a waitlist entry for the lottery and can find it again from the dashboard.

### US-04 Book a campsite after winning a lottery

**As an** entrant with a winning invitation,  
**I want to** select and confirm available nights,  
**So that** my group has a reserved stay.

1. Open **My Reservations**, then **Current reservations**.
2. Tap **Reserve** on the **You won a lottery!** card.
3. In **Reserve a campsite**, select an eligible campsite and the first night of the stay. For a longer stay, select the last night too. Accept the campsite rules and tap **Confirm**.
4. Review the **Reservation booked!** dialog and tap **OK**. The reservation appears under **Active**.

<img src="./assets/user-flows/us-04-book-reservation.svg" alt="US-04. Open the winning invitation, choose available nights and accept the rules, then review the booking confirmation.">

**Expected outcome** — The invitation becomes an active reservation for the selected campsite and stay dates.

### US-05 Cancel an upcoming reservation

**As an** entrant with an upcoming reservation,  
**I want to** cancel it from the app,  
**So that** my reservation list reflects that I will no longer use the booking.

1. Open **My Reservations**, then **Current reservations**.
2. Tap **Cancel** on the upcoming reservation. The app submits the cancellation from that action.
3. Tap **OK** on **Reservation cancelled**. Return to **My Reservations** and open **Cancelled reservations** to see the booking.

<img src="./assets/user-flows/us-05-cancel-reservation.svg" alt="US-05. Cancel a future reservation, acknowledge the result, and find it in Cancelled reservations.">

**Expected outcome** — The booking leaves the active list and appears in **Cancelled reservations**.

### US-06 Register a campsite

**As a** campsite owner,  
**I want to** register a campsite with its location, capacity, and listing details,  
**So that** other users can find it and I can manage it from my campsite list.

1. Open **View my campsites** and tap **Register a new campsite** in the owned campsite search.
2. Enter an unused campsite name, a complete street address, and the maximum occupancy. Use **Description (amenities)** to describe the site and its amenities. Add any applicable rules, tags, or a photo.
3. Tap **Register Campsite**. Back in **View my campsites**, look for the new listing. Clear any search or filters that would hide it.

<img src="./assets/user-flows/us-06-register-campsite.svg" alt="US-06. Open the owned campsite search, fill the registration form, and locate the saved listing.">

**Expected outcome** — The campsite is saved, linked to the owner’s profile, and available in their campsite list.
