A list of endpoints for access. Excludes those used for testing. 
Note: These endpoints all produce and consume JSON.

## Validation
### GET: /api/validate
Checks that a JWT token is valid <br>
_Response:_ 204 No Content

## Pairing
### POST: /api/pairing/matchBuddy
Finds possible buddy matches for a user given a list of course IDs to match through <br>
_Request Body:_ Array of course IDs under "courseIds" key <br>
_Response:_ 200 OK <br>
_Response Body:_ Array of Users

## Communication
### GET: /api/communication/messages/{id}
Gets an array of all messages sent to user id specified in path <br>
_Response:_ 200 OK <br>
_Response Body:_ Array of Messages

### GET: /api/communication/chatlist
Gets an array of all the chatroom's associated with a given user <br>
_Response_: 200 OK <br>
_Response Body:_ Array of Chats

### DELETE: /api/communication/messages/{id}
Deletes all messages between the current user and the given user id <br>
_Response:_ 200 OK <br>

## Timetable
### POST: /api/timetable/users/upload
Upload a course timetable URL for the current table <br>
_Request Body:_ String containing URL to timetable  <br>
_Response:_ 200 OK

### POST: /api/timetable/users/upload/file
Upload a course timetable .ics file for the current table <br>
_Request Body:_ MultipartFile containing the .ics timetable file <br>
_Response:_ 200 OK

### GET: /api/timetable/users/courses
Gets the current user's courses <br>
_Response:_ 200 OK <br>
_Response Body:_ Array of Courses taken by current User

### GET: /api/timetable/users/courses/{id}
Gets the courses for a specified user id in path <br>
_Response:_ 200 OK <br>
_Response Body:_ Array of Courses taken by specified User

### GET: /api/timetable/course/{id}
Get a course by specified course id in path <br>
_Response:_ 200 OK <br>
_Response Body:_ Course corresponding to specified id

### DELETE: /api/timetable/course/{id}
Delete a course by specified course id in path, for current user to withdraw from course <br>
_Response:_ 200 OK <br>

## Users
### GET: /api/users
Get the current User <br>
_Response:_ 200 OK <br>
_Response Body:_ Current User

### PUT: /api/users
Update the pairingEnabled field in current User <br>
_Request Body:_ Boolean to set pairingEnabled to <br>
_Response:_ 200 OK <br>
_Response Body:_ User with updated pairingEnabled value

### POST: /api/users/buddy/{id}
Add a buddy with specified id in path, to current User <br>
_Response:_ 200 OK <br>

### DELETE: /api/users/buddy/{id}
Delete a buddy with specified id in path, to current User <br>
_Response:_ 200 OK <br>

### GET: /api/users/{id}
Get a User with specified id in path <br>
_Response:_ 200 OK <br>
_Response Body:_ User corresponding to specified id

### GET: /api/users/login
User logging in using Google <br>
_Response:_ 200 OK <br>

### GET: /api/users/buddy
Gets a list of buddies of a User <br>
_Response:_ 200 OK <br>
_Response Body:_ Array of Users who are "buddies" to current User

### GET: /api/users/buddy/course/{course_id}
Gets a list of buddies of a User from a given course <br>
_Response:_ 200 OK <br>
_Response Body:_ Array of Users who are "buddies" to current User from a given course

### POST: /api/users/block/{id}
Add a blocked user with specified id in path, blocked by current User <br>
_Response:_ 200 OK <br>

### GET: /api/users/block
Gets a list of users blocked by current User <br>
_Response:_ 200 OK <br>
_Response Body:_ Array of Users who are "blocked" by current User

### DELETE: /api/users/unblock/{id}
Unblocks an existing blocked user <br>
_Response:_ 200 OK <br>

### POST: /api/users/report/{id}
Add a reported user with specified id in path, reported by current User <br>
_Response:_ 200 OK <br>