### MainView << View >>

| Responsibilities | Collaborators |
| --- | --- |
| Show Discover, My Entries, Inbox, and Profile in the bottom navigation bar. | DiscoverView, MyEntriesView, InboxView, ProfileView |
| Show the selected screen and keep the bottom navigation available. | DiscoverView, MyEntriesView, InboxView, ProfileView |

### DiscoverView << View >>

| Responsibilities | Collaborators |
| --- | --- |
| Show search and filter controls, send search requests, and display matching campsites. | CampsiteSearch |
| Show featured campsites with their photos and locations. | Campsite, CampsiteSearch, Profile |
| Let the user open campsite details or the QR scanner. | CampsiteDetailsView, QRScannerView |

### MyEntriesView << View >>

| Responsibilities | Collaborators |
| --- | --- |
| Show the lotteries and waiting lists the entrant has joined. | Lottery, Profile |
| Show the owner's created lotteries. | Lottery, Profile |
| Show an Add Lottery button in the top-right corner when the profile has owner access. | Profile, LotterySetupView |
| Open waitlist details or booking options after a win. | WaitlistView, BookingView |
| Show an empty message when there are no entries or lotteries. | Lottery |

### InboxView << View >>

| Responsibilities | Collaborators |
| --- | --- |
| Use the same inbox layout for entrants, owners, and admins. | Profile |
| Show notifications and messages addressed to the current user. | AppNotification, Message, Profile |
| Show unread items and let the user open their details. | AppNotification, Message, MessagesView |

### ProfileView << View >>

| Responsibilities | Collaborators |
| --- | --- |
| Show personal details, photo, notification preferences, and profile editing or deletion options. | Profile |
| Show owner tools for managing campsites, availability, and reservations. | Profile, CampsiteFormView, AvailabilityCalendarView, ReservationListView |
| Show admin tools for removing content and reviewing logs. | Profile, ModerationView, ActivityLogsView |
| Let the user switch between their assigned roles. | Profile, MainView |
