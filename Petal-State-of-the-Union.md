Welcome to the Petal wiki!

2/26/2016

**Current & Next Steps:**
* The choose events pages are fully styled & look great.
* A random background image is loaded for the choose events page - it would be good if the user chose this image in the create events section.
* **Create Events** page has all of the fields added for it. Including the google places autocomplete widget for the address.
    * All of these fields need to be hooked up to the data model, sent to the database, then displayed in the choose events page instead of placeholder text.
    * A new field will be added to the events, which is their latLong position.
* **Liked Events:**
    * A click listener has been implemented that will launch an events details page.
* **Event Details: **
    * The events details activity will need to be created.
    * If the user created that event, they should be able to delete it here.

**Next Steps**
* Tie up all of these many loose ends listed above.
* Geolocate the user.
* run the events query based on their location to nearby events.

**Backlog**
* Make the google address search field match the other inputs

***

2/21/2016
**Current:**
* Able to authenticate a user
* Able to look through events, create an event and view a list of liked events. All backed up in SQL DB.

**Next Steps**
These is the progression I am working on for adding images to the app
* Load an image from the web and place on the event card - may have to queue up a list of events so they load smoothly.
* Load images based on the title.
* Allow user to select an image based on the title when creating the event.

**Long Term**
* Add in dates, times and other fields into the event.
* Geolocate user

***

2/19/2016

**Current:**
* Able to login, register & retrieve user data to a SQL database.
* Have a relational database set up in SQL.
* Able to retrieve an Event from SQL.
* Able to create an event (exists in memory only).
* Able to create a list of liked events (memory only).

**Next Steps:** 
* Save created events to database.
* Load list of liked events from DB & display to user.
* Update UI.

**Long Term**
* Consider solutions for displaying background images.
* Geo locating user
* Maybe better solution for sending SQL queries.

***