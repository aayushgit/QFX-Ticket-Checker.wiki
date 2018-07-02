## Introduction
QFX-Ticket-Checker is a web-based application that checks for new released movies in QFX and sends automatic mails to the subscribeed users. The user can visit the site and subscribe using their email address. After subscription, if any new movie releases, the system will automatically send emails of the movie arrival along with the link that directs them to booking page of QFX.

## Requirements 
### User Requirements
+ The user shall be able to provide their email addresses and subscribe for the service.
+ An email will be able subscribe only once into the system. If same email is used to subscribe into the sytem more than once, an error message is shown to the user.

### System Requirements
+ The system will check for the new movie arrival once a day.
+ The system will send email for each subscribed user only when a new movie arrival is found.
+ The email shall contain the new released movie name along with the link that redirects to the QFX ticket booking page for that movie.

### Data Requirements
+ The email of all the subscribed users will be stored in the database.
+ The data of new arrived movies will be stored in the database that contains the movie title and the link for booking.
+ The data of the movies will be automatically removed after a month.