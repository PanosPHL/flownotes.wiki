## _API Endpoints_

### csrf
* _GET api/csrf/token_
  * Return's the session's csrf token

### flows
* _POST api/flows_
  * Adds a new flow to the user's collection/site database
  * Also adds a new video if it doesn't already exist in the database
* _GET api/flows/:id_
  * Returns a specific flow record
* _PUT api/flows/:id_
  * Updates the title to a flow record
* _DELETE api/flows/:id_
  * Delete a flow record
* _PUT api/flows_
  * Makes a request to the YouTube Data API and validates that the video URL exists
* _GET api/flows/recent_
  * Retrieves the four most recent flows for the homepage

### notes
* _POST api/notes_
  * Adds a note to a flow
* _PUT api/notes/:id_
  * Updates a note record
* _DELETE api/notes/:id_
  * Deletes a note

### session
* _GET api/session_
  * Returns the current user if there is one
* _GET api/session/data_
  * Returns all of the data to populate the initial application state
* _PUT api/session_
  * Logs a user in and returns a JWT
* _DELETE api/session_
  * Logs a user out and clears the JWT from their cookies

### users
* _GET api/users_
  * Returns all registered site users
* _POST api/users_
  * Signs a user up and logs them in
* _GET api/users/:id/flows
  * Returns all of the flows for a given user
* _GET api/users/:id/notes
 * Returns all of the notes for a given user

### videos
* _GET api/videos_
  * Returns records of all the YouTube videos that have been used to create a flow