A list of entities for the backend database to store the data. Note: These data are stored JPA module of Spring Data.
# Course
[Course] is the entity that describe a course that students may take that is contained in their timetable. Each course will be stored with a uniquely identified ID, a course name, a semester parameter, a student count and a updated time and is linked to a set of users that take this course.
| Attribute  | Type |
| ------------- | ------------- |
| COURSE_ID  | Long  |
| COURSE_NAME  | String  |
| SEMESTER | String |
| STUDENT_COUNT | Integer |
| TIME_UPDATED | Timestamp |
# User
[user] entity is created to identify and store the data of a user object in this application. Each application user account would be stored with a uniquely identified ID, a user name, a unique user email, a setting parameter to enable to be paired or not, and will be linked to a set of courses they take.
| Attribute  | Type |
| ------------- | ------------- |
| Id  | Long  |
| USER_NAME  | String  |
| USER_EMAIL | String |
| USER_PAIRING_ENABLED | Boolean |
# Buddies
[Buddies] entity describe the relationship between two users that is considered matched(buddied with). Each [buddies] record stored in the database contains a unique Id and both users’ id. It is enforced that the user_0_ID is logically smaller than USER_1_ID when each [buddies] record is entered to the database to ensure one relation per buddy pair.
| Attribute  | Type |
| ------------- | ------------- |
| Id  | Long  |
| USER_0_ID | Long |
| USER_1_ID | Long |
# Blocked Buddies
[BlockedBuddies] entity describe the relationship between two users that is considered blocked(one has blocked the other). Each [BlockedBuddies] record stored in the database contains a unique Id and both users’ id. It is enforced that the USER_BLOCKER_ID is before the USER_BLOCKED_ID when each [BlockedBuddies] record is entered to the database to ensure one relation per blocked buddy pair.
| Attribute  | Type |
| ------------- | ------------- |
| Id  | Long  |
| USER_BLOCKER_ID | Long |
| USER_BLOCKED_ID | Long |
# Reported Buddies
[ReportedBuddies] entity describe the relationship between two users that is considered reported(one has reported the other). Each [ReportedBuddies] record stored in the database contains a unique Id and both users’ id. There can be any number of relations per reported buddy pair as any number of offences by one user can be found and reported by another user.
| Attribute  | Type |
| ------------- | ------------- |
| Id  | Long  |
| USER_REPORTER_ID | Long |
| USER_REPORTED_ID | Long |
| REPORT_INFO | String |
| IS_REPORT_READ | boolean |
| IS_REPORT_RESOLVED | boolean |
# Message
[Message] entity describe a message that is sent in the chat channel between two users. Each [message] record in the database contains a unique id, a sender’s id, a receiver’s id and its time, content and a Boolean whether the message has been read or not.
| Attribute  | Type |
| ------------- | ------------- |
| Id | Long  |
| SENDER_ID  | Long |
| RECEIVER_ID | Long |
| Timestamp | Timestamp |
| Content | String |
| isRead | Boolean |
# Entity Relationship Diagram
![image](https://user-images.githubusercontent.com/14985050/161671879-614e4ff7-4a18-40e8-9ecb-7d400bb534ac.png)