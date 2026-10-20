### Lottery 

| Responsibilities | Collaborators |
| --- | --- |
| Store its ID, creator, campsites, registration dates, booking period, and number of winners. | Profile, UserRepository |
| Keep the waiting list and draw results. | MyEntriesView |

### QRScanner

| Responsibilities | Collaborators |
| --- | --- |
| Read a QR code and identify the campsite. | Campsite |

### Campsite 

| Responsibilities | Collaborators |
| --- | --- |
| Store all campsite's name, location, description, occupancy, and photo. |Reservation, Lottery|
| Have a specific QR Code for each site | Reservation, QRScanner, UserRepository|

### Time/Date

| Responsibilities | Collaborators |
| --- | --- |
|Show time and date a campsite can be booked or is booked | Reservations | 

### Notifications
| Responsibilities | Collaborators |
| --- | --- |
|Give out notifications on reserving a site | Reservation | 
|Give out notifications on winning or losing a lottery | Lottery | 
|Give out notifications on cancelling a reservation | Reservation, MyEntriesView, InboxView | 

### CampRating 
| Responsibilities | Collaborators |
| --- | --- |
| Have the ability to give a rating on a campsite| Campsite | 

### Messages 
| Responsibilities | Collaborators |
| --- | --- |
| Save all the message between an owner and entrant | Profile, UserRepository, MessageView, FireBase | 





