### Lottery 
| Responsibilities | Collaborators |
| --- | --- |
| Store its ID, creator, campsite(s), registration dates, booking period, and number of winners. | Profile, UserRepository |
| Keep the waiting list and draw results. | MyEntriesView, Campsite | 

### QRScanner

| Responsibilities | Collaborators |
| --- | --- |
| Read a QR code and identify the campsite. | Campsite |

### CollectionOfCampsite 
| Responsibilities | Collaborators |
| --- | --- |
| This is meant to store the entire database of all the campsites we have in our database | Campsite, Firebase | 


### Campsite 
| Responsibilities | Collaborators |
| --- | --- |
| Stores a campsite's name, location, description, occupancy, and photo. |Reservation, Lottery|
| Have a specific QR Code for each site | Reservation, QRScanner, UserRepository, Profile|
| Each Entrant are allowed to give a the campsite a rating |  | 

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


### Messages 
| Responsibilities | Collaborators |
| --- | --- |
| Save all the message between an owner and entrant | Profile, UserRepository, MessageView, FireBase | 





