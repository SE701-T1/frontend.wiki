# Possible Frontend Additions:
1. Add a search function in the chat page to allow users to search their historical messages. 
2. Allow users to unmatched, blocks or report their buddies.
3. Allow users to remove conversations.
4. Create group chat for all users that takes the same paper. 
5. Add front end display of timetable options (relies on 6. in backend additions)
6. Use Google profile images
7. Popup component for uploading class timetable to support timetable in background.
8. Adding "no more buddies" state for pairing popup.
9. Improve the test total code coverage - it is currently below 35%

# Possible Backend Additions:

1. Endpoint implementation for notifications (notify the user of chats received)
2. Update the Matching Buddy algorithm to perform matches based on how similar the courses are that are passed in (see issue #124 on backend)
3. Add group chat options (would likely require the editing of some data models).
4. Add timetable options (ie class times, streams)
5. Save a user's Google profile image URL on log in + endpoint to retrieve a user's image URL
6. Add integration tests for SocketIO events