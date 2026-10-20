### MainView 

| Responsibilities | Collaborators |
| --- | --- |
| Show Discover, My Entries, Inbox, and Profile in the bottom navigation bar. | DiscoverView, MyEntriesView, InboxView, ProfileView |
| Show the selected screen  and the navigation available. | DiscoverView, MyEntriesView, InboxView, ProfileView |

### DiscoverView 

| Responsibilities | Collaborators |
| --- | --- |
| Show search and filter controls, send search requests, and display matching campsites. | CampsiteSearch |
| Show featured campsites with their photos and locations. | Campsite, CollecionofCampsites, Profile |
| Let the user open campsite details or the QR scanner. | CollecionofCampsites, QRScannerView |

### MyEntriesView 
| Responsibilities | Collaborators |
| --- | --- |
| Show the lotteries and waiting lists the entrant has joined. | Lottery, Profile |
| Show the owner's created lotteries. | Lottery, Profile |
| Show an Add Lottery button in the top-right corner when the profile has owner access. | Profile|
| Open waitlist details or booking options after a win. | WaitlistView, ReservationListView |
| Show an empty message when there are no entries or lotteries. | Lottery |

### WaitlistView 
| Responsibilities | Collaborators |
| --- | --- |
| Give information about what is going on in the waitlist and what position your in | Campsite, Firebase | 

### InboxView
| Responsibilities | Collaborators |
| --- | --- |
| Use the same inbox layout for entrants, owners, and admins. | Profile |
| Show notifications and messages addressed to the current user. | AppNotification, Message, Profile |
| Show unread items and let the user open their details. | AppNotification, Message, MessagesView |

### MessagesView  
| Responsibilities | Collaborators |
| --- | --- |
| Show all messages between you and other people in the past| Messages | 


### AppNotification 
| Responsibilities | Collaborators |
| --- | --- |
| This will show the recent alerts that was pushed to a person device | Campsite,Firebase, Notification  | 
| IF you win a lottery you will get a Notification too or important events | Notification | 


### ProfileView 

| Responsibilities | Collaborators |
| --- | --- |
| Show personal details, photo, notification preferences, and profile editing or deletion options. | Profile |
| Show owner tools for managing campsites, availability, and reservations. | Profile, AvailabilityCalendarView, ReservationListView |
| Show admin tools for removing content and reviewing logs. | Profile |
| Let the user switch between their assigned roles. | Profile, MainView |


### AvailabilityCalendarView 
| Responsibilities | Collaborators |
| --- | --- |
| Show bookings and past bookings | UserRepository, Profile | 

### ReservationListView 
| Responsibilities | Collaborators |
| --- | --- |
| Show all the reservations that you have made currently or in the past | Profile, UserRepository, Reservation | 









