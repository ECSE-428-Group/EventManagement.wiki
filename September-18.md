## Meeting 2 Minutes

### Members Present: Everyone

### Date: Tuesday, September 18

## Goal

The goal of this meeting is to finalize the project vote and outline the project's major features.

## Design Decisions

The team has voted on implementing an app where people can create events that they’re going to, with a description, and a location (googleAPI maps), pictures, others can comment and like on the event. etc. Users will be allowed to search up events.

We have brainstormed the following aspects of some components of the web application:

Event has its own page

Landing page is current popular events, recommended events

### Event Page
* Date
* Categories → Ties in with profile interests optional
* Description
* Location → google map API
* List of attendees (RSVP options: Going, maybe, not going)
* RSVP Date ** OPTIONAL**
* Third party ticket buying website
* Organizer profile
* Picture, set of pictures
* Multiple organizers, Admins
* Set a setting by organizers if attendees can see other attendees
* On the day, you need to confirm that you attended the event. (confirm on website) **OPTIONAL**
* Admin can deny/kick out attendees
* Event pages can be private

### Post
* Picture
* Caption
* Tags
* Comment
* Like (React?)

### Profile/Person
* Vaccinated status
* Interests
* Antivax profile marker
* People can set themselves as anonymous attendee to others, but not to admins
*  Followed/Starred organizers optional
* Email invites → invitee needs to make an account if needed
