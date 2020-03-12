

# Owen's original email from 16th May 2016

Hi Software Team,

Here's a link to the feature request pondering I've been doing following chats in the Comms Slack channel:

**Google doc link removed see below**

The idea would be to simplify the way Events are booked, announced and managed between the various teams (primarily Events, Membership & Comms).  So in a "user story" world I guess the index cards would read:

As a member of the Events team
I need a simple way to book, update and cancel events
So that
* A google calendar appointment is created, edited or cancelled
* (optional) An event is created, edited or cancelled in Eventbrite
* (optional) An event is created, edited or cancelled on Facebook
* A message is sent to Membership so they can arrange cover if needed
* A message is sent to Comms so they can promote the event that includes links to the content for the event
I know that's a "epic" and really ought to be broken down in to individual user stories; I can do that if it would help?

Thanks,

Owen

# Google doc content
Talk to Matt/James/Rob on a Wednesday evening, or write up some notes on what your looking for and paste here or email software@

* Would it be possible to update (add/edit/delete) Google Calendar appointments via an API?
  * Can it add attendees so they get emails (thinking Events@, Comms@ & Membership@)
  * Calendar API docs: https://developers.google.com/google-apps/calendar/
* Would it be possible to update (add/edit/delete) Facebook Events via an API?
  * FB API docs: https://developers.facebook.com/docs/graph-api/reference/event/
* Would it be possible to post FB status updated via an API?
  * FB API docs: https://developers.facebook.com/docs/pages/publishing
* Would it be possible to update (add/edit/delete) EventBrite events via an API?
  * EventBrite API docs: https://www.eventbrite.com/developer/v3/endpoints/events/
* Would it be possible to tie all of these things together into a “Hackspace Portal” where people with the right permissions can read/edit/delete things?
  * Priority being updating the Calendar
  * Items being posted to FB or EB would need to be optional as not all calendar items should have FB events and even less will require tickets

