# **Backend Routes**
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
**`users`**
* `GET /api/events/author_id` - returns the page of the author of the event, which includes a follow button as well as all of their current events as well as past events
* `POST /api/users/:id` signs up a new user and assigned. him as the current user


**`session`**
* `POST /api/session` log in - current user info
* `DELETE /api/session` log out of current session

**`events`**
* `GET /api/events/event_id` returns details for a single event (with the date and start time/end time).
* `GET /api/events` shows all events
* `POST /api/events` create an event
* `PATCH /api/events/:id` allows you to edit an event (if correct currentUser)
* `GET /api/events/:search`allows user to search for events

**`registration`**
* `POST /api/registration/:events_id` add registration
* `DELETE /api/registration/:events_id` 
* `GET /api/registration/:buyer_id` shows registration information (if correct currentUser)

**`categories`**
* `GET api/categories` displays a page of different categories
* `GET /api/categories/:search` allows user to search for events by category.

**`bookmark_events`**
* `GET api/bookmark_events/:bookmarker_id` returns all bookmarked events (if correct currentUser)
* `GET api/bookmark_events/:bookmarked_event_id` returns particular event that has been bookmarked (if correct currentUser)
* `POST api/bookmark_events` creates a new bookmark 
* `DELETE api/bookmark_events` deletes an existing bookmark
