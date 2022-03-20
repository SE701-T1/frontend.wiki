The critical path and overall architecture design of backend services. 

# Critical Path 
![SE701CriticalPathDiagram drawio](https://user-images.githubusercontent.com/63990089/159149346-511b2833-478d-4f60-8dd0-ab996c74c81d.png)

# User Service
Handles all requests related to user information. Used by all services. 
* Retrieves User (Checks if User exists)
* Retrieves User's Buddies (Checks if Buddy pair exists)
* Adds new Buddy
* Deletes Buddy 
* User Login 

![UserServiceDiagram (5)](https://user-images.githubusercontent.com/63990089/159148123-c171c303-71db-44e4-99e9-359923e61cd1.png)

# Timetable Service
Handles all requests related to uploading and viewing courses and timetables.
* Upload & View timetable courses
* View enabled courses
* View specific course
* View entire course list

![TimetableServiceDiagram (4)](https://user-images.githubusercontent.com/63990089/159148711-a297a26b-cdd8-4595-bee7-f9d93271b161.png)

# Pairing Service
Handles all requests related to finding and matching buddies using timetable courses. 
* Finds and matches a valid buddy

![PairingServiceDiagram (4)](https://user-images.githubusercontent.com/63990089/159148653-08a64390-ad5f-489c-aca9-da0919f0d420.png)

# Communication Service
Handles all requests related to communicated with buddies. 
* Retrieve messages
* Retrieve Chatrooms 
* Send messages

![CommunicationServiceDiagram(4)](https://user-images.githubusercontent.com/63990089/159148698-2fea9bf9-fbf4-409a-83e8-d6a5e026ee1d.png)
