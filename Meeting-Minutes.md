# 🗓️ 18th March (Timetable Team)

**Time:** 10:00am - 11:00am

**🖋️ Notes**

* To do important before demo and project hand over :
  * URL endpoint. 
  * Course Page Scaffold
  * Routing on front end - taken to timetable upload page when click upload button
* Documentation needs:
  * Designs - link to figma
  * Page in wiki 
  * Possible expansion of features - include more detail about courses etc
  * Link to buddies that a user has - backend endpoint - Daniel to do
  * Team Structure/Management
  * Jess to confirm documentation tasks needed and then we can allocate

# 🗓️ 18th March (Messaging Team)

**Time:** 09:00pm - 10:00pm

**📃 Agenda**

* Issues 
* Wiki

**🖋️ Notes**

* Overview
  * Socket.io - Making PR, gave up testing - tonight (Danil)
  * Pairing Page - DONE (Kirsty)
  * Popup - Reformatting -ETA tmw morning done by 12 pm (Lilly)
  * Chat listing (Stephy)
  * Mobile version
  * Still need to connect stuff 
  * API endpoint - good draft PR (SV)
  * Unit tests
  * Blocker - endpoint not implemented
* Issues
  * Chat time like messenger

<img width="790" alt="image" src="https://user-images.githubusercontent.com/39754888/159107269-0faa2c0c-9e29-407d-923e-f3b6f387d2d3.png">

**💻 Action Points**

* Issues to setup
  * Need to setup connection between Pairing and Popup Issues - Kirsty
* SV - setup github workflows



# 🗓️ 17th March (Users Team)

**Time:** 12:00pm - 01:00pm

**📃 Agenda**

* Frontend
  * Are changes from the Login page merged in? If so, we should create a ticket for embedding the authentication logic into that page.
    * Discuss the changes of endpoints for the login page and dashboard
  * Requirement of a log out button on the Nav component
  * Discuss the creation of the settings page, which may consist of just one button
* Backend
  * Really good work on the /login endpoint, is that issue completed or any small tasks are remaining?
    * Aside: If CSRF protection has been enabled again after pushing the changes, how will the FE be able to communicate with the BE?
    * Is there a way to disable auth for some endpoints?
  * Discuss the progress for the /validate endpoint
    * No issue currently for this task
  * Discuss the progress for the middleware
    * Issue already exists
* What documentation should we write for our team’s work?
  * All our issues / PRs are detailed, great to see :)
  * A good description of the full auth process in the wiki
* Reminder to label all our issues with “Team: Users”

**🖋️ Notes**

* Wrote the issue together for the /validate endpoint to verify the JWT tokens on the FE.
  * Discussed why this endpoint was required in the first place. Becausue some of the auth pages might not make BE requests, hence we need a quick way to find out whether the JWT is valid.
* Went through the issues created between this meeting and previous, and LGTMed everything and made changes if required.
* Implementation details about how the toggling button would work
* Discussing whether endpoints can be ignored in the Auth middleware

**💻 Action Points**

* Check if the button is working properly. If not, create an issue for adding an arrow function into the onSuccess handler (Dhvani)
* Check whether the login page works on the /login endpoint with the current Google console configuration (Dhvani)
* Ticket: Create the log out button in the Nav component (Dhvani)
* Ticket: Work on the UI of the setting page which will consist of a single toggle button for user pairing enabled. (Dhvani)
* Ticket: Add the authorization logic into the Login component and change the routes structure (Shrey)
* Work on the implement validate endpoint issue (Yulia)
* Ticket: Fixing the schema of user-buddies pairing (CZ)
* The middleware and /authorize needs to be worked on
* Tentative due date for 18th March



# 🗓️ 16th March (Messaging Team)

**Lead:** CZ

**Absend:** Ibrahim

**📃 Agenda**

* Sprint Retrospective
* Sprint update

**🖋️ Notes**

* Pairing result pop up component #12  Not done
* Chat Top bar #NA 1 Need to make a PR
* Pages 
  * Pairing courses page
  * Chat page
  * Popup component logic
* People who finish should work on documentation

<img width="785" alt="image" src="https://user-images.githubusercontent.com/39754888/159107083-9590635d-d06f-4d94-9609-7bbe91fefb87.png">
<img width="785" alt="image" src="https://user-images.githubusercontent.com/39754888/159107091-a5c41984-761a-4c45-9c0a-bc830ee6ab83.png">



# 🗓️ 16th March (Communications Team)

**Time:** 06:00pm - 07:00pm

**📃 Agenda**

* Assign tasks further
* Discuss issues needed to be doe
* Bring up any problems

**🖋️ Notes**

* Most people are on track to completing their issues
* Some issues were blocked so people couldn’t complete them
* More issues will need to be further assigned but that can’t happen till existing and allocated issues are resolved
* Sprint till Friday.



# 🗓️ 15th March (Full Team)

**Time:** 05:00pm - 06:00pm

**📃 Agenda**

* Team updates:
  * Timetable
    * Decided calendar style layout is out of scope
    * Decided to just display courses on timetable page (more appropriate to call it courses page)
    * Decided to include withdraw button with courses, and buddys that a user has been paired with
    * Investigated .ics file and how to upload and process this
    * Scaffolded Upload Page
    * Implemented timetable endpoint
    * Can retrieve courses from .ics file
    * Working on allowing upload of a .ics file
    * Working on populating each user with their courses
    * Working on populating courses and students within the courses
  * Communication
    * Met with someone from Messaging team
    * Decided on Socket I/O library
    * Decided on endpoints and events needed
    * Decided on data models needed
    * Implemented Socket I/O library
    * Implementing data models and API specification
    * Implementing core events to handle sending and receiving messages
  * Pairing
    * Met with messaging team and defined the main endpoints required
    * 2 of the 3 blank endpoints setup, 1 is a bit more dependent on course entity being setup
    * Course-Students schema is being setup at the moment, with integration test for testing database
    * After this pr we will implement the logic for the actual endpoints
  * Messaging
    * Met with pairing & comms team 
    * Addition of the Figma designs (and moving towards creating these components, please use references hahaha) 
    * Routes have been added (and can be tested)
    * Addition of navigation bar within the front end 
    * Building components - profile pictures, loading components etc., - can likely be used across the board
    * Working on pairing UI
  * Users
    * Frontend: 
      * WD: The carousel and login UI button component have been implemented, so the next task is to merge these into a new page component called Login- (+ make it responsive)
      * TBD: Planning the preferences screen to toggle pairing mode
    * Backend:
      * WD: Users entity is created which has a unique ID + personal information and its related to an entity called Buddies.
      * WD: /pairingEnabled endpoint has been implemented to configure that flag
      * Give a brief overview of how the authentication will work across the app
      * D: Axios interceptors for creating requests that need auth?
      * TBD: BE middleware has to be implemented (Issue 57)
* Discussion of issues requiring multiple teams or full-team
* Label for the team responsible? Looking through all issues is a bit overwhelming
* Reminder to write issues, review issues, review pr’s (these are how we are all individually assessed)
* Also to assign yourself and update labels on issues that you are working on
* Proposal to do the majority of the documentation/wiki work over the weekend?
* Other documentation we need to work on:
  * Short README file for both the repositories briefly explaining the project.
  * Formally document the “Approval Process” in the wiki
  * Reminder: When issues are closed, we have to manually change the “Status: In Progress” flag to “Status: Completed”
  * Should we update the Contributors list on README to reflect the team structure?
  * Document the usage of custom issue labels on the wiki

**🖋️ Notes**

* Timetables
  * Working through gotten a basic endpoint up and running
  * Parsing of ics file done
  * Front end upload of ics also being worked on
* Communication
  * Started socket.io, implemented it, currently working on the models 
  * Setting up events for sending and receiving of messages
* Messaging:
  * New figma designed and implemented into the project
  * New routes setup and able to be tested
  * Starting building components
  * Built a loading component that can be used for wip endpoints
  * MIA member, James was to get in contact with them
* Users:
  * FE worked on the relevant components
  * Goal to make it responsive
  * preferences/settings
    * If anything needs to be added get in touch ASAP
    * BE working on the user entity
    * Pairing enabled endpoint is able to be contacted by frontend and toggle the flag
* Discussion of User authentications
  * For anything requiring authentication will need to use a routing component
  * Backend looking at including middleware for intercepting requests and checking jwt tokens, 
  * After login endpoint is setup for google auth, a token is returned to FE 
* Front end
  * Use axios instead of fetch, includes authorization header automatically, compared to using fetch which would require manual addition of the header
* Label for teams who assigned
  * Team agreement for creation of new issues to reflect the team it is for
    * Timetable team
    * Communication Team
    * Pairing team
    * Messaging team
    * Users team



# 🗓️ 14th March (Users Team)

**Time:** 08:30pm - 09:00pm

**🖋️ Notes**

* Going through the draw.io diagram to just see how the authentication flow would work.
* Decided that the Google JWT is only used during the login stage, but then after that we will generate our own JWT
  * This avoids the problem of expiring Google JWT
  * We also don’t need to check against google servers each time the user sends a request to the backend.

**💻 Action Points**

* Issue BE: Getting the JWT from Google, and generating our own JWT (persisting that)
* Issue FE: Putting together a Login page component that includes the button and the carousel component created earlier.
  * This would also include a call to the backend to transfer Google JWT to the backend.
  * Making it responsive (media queries)
* Another action point for the frontend team is to work on creating the global store.
* Issue BE: Adding auth method to UserService which can be called by all other endpoints
  * This checks that the given JWT exists in the user table
  * Return id from JWT if possible so other endpoints can use the id
  * Remove id from UserDTO
* Due on Wednesday night

**Post-Meeting Discussion**

* Creating an issue for implementing an endpoint which verifies our custom JWT.
  * It would return 2xx for success, and 4xx for failure.

**Useful Links**

* https://www.baeldung.com/spring-mvc-handlerinterceptor 
* https://github.com/eugenp/tutorials/blob/master/spring-security-modules/spring-security-web-mvc-custom/src/main/java/com/baeldung/web/interceptor/UserInterceptor.java



# 🗓️ 14th March (Timetable Team)

**Time:** 05:00pm - 06:00pm

**🖋️ Notes**

* Figure out how to parse the ics file. If we get the string that comes after the summary field we can filter out duplicates.
* Created basic endpoints for courses.
* Figure out how to process the ical file. No restrictions for now so we can store how we like. We decided to leave the data as a list of strings? Once we have a demo then we can add more data.
* Potentially add tag for teams in issues
* Upload file implementation :
  * Frontend team supplies the url and the backend team can query it to retrieve the file.
* Issues Frontend
  * Style Courses Page #21
  * Style Timetable Upload Page #20
  * Scaffold Courses Page #19
  * Implement frontend of file upload #18
  * Scaffold Upload Page #17
  * Link URL input on upload page #47
* Issues Backend
  * Endpoint to take in Timetable file #51
  * Endpoint for Timetable file upload #52



# 🗓️ 14th March (Communications Team)

**Time:** 12:00pm - 01:00pm

**📃 Agenda**

* Discuss points from the Backend meeting
* Discuss points from the Messaging team meeting or points for the messaging team
* Discuss what needs to be done for communications
* Discuss the experiences we have for task allocation
* Allocate tasks

**🖋️ Notes**

* Issues to create and do
* Use websocket class to enable the doc screen. Stomp maybe? JS library
* Check messaging design on figma
* Socket i/o - unique ID for rooms 
* Will have a history bank which is a database, socket I/O library
* Initially connection for all will be send back things you missed
* Want 1 room per chat, anyone in the room can see chat.
* Notification is out of scope (will need to store state of read)
* Messages successfully sent will be read.
* Planning what needs to be done
* Write in JPA entities.
* Will need a table to find all the people in room
* Room concept:send message to all the people in room or send message through backend with ID (server handles for who to message)

<img width="780" alt="image" src="https://user-images.githubusercontent.com/39754888/159106116-238f093a-f5df-4aea-93da-92b647b85e3f.png">
<img width="778" alt="image" src="https://user-images.githubusercontent.com/39754888/159106131-e291a4d8-8dd3-4ca5-9d7b-53f95f87d9e4.png">

**💻 Action Points**

* Add communication Message if necessary (if socket io cannot have same functionality)
* Assign Issues
  * Setup socket I/O library to java project - Eric
  * Setup data models + database - Tyler (Eric can help)
  * Implement API specification - Pooja
  * SendMessage + ReceiveMessage - Nicholas



# 🗓️ 12th March (Messaging Team)

**Time:** 04:00pm - 05:00pm

**Lead:** Lilly

**Time:** Ibrahim

**📃 Agenda**

* Go through last meeting action points
* Review new figma design
* Review issues
* Setup for meeting w/ Pairing team
* Sprints

**🖋️ Notes**

* Action Points from last meeting
* Have we managed to get in contact with Ibrahim
* Done issues
* Review new Figma design
* Sprint length - 3 days

**💻 Action Points**

* Discussions with Pairing team: 
  * Finding a buddy for papers: how will API look? 
    * Based on courses you have, one buddy at a single point in time
    * One buddy you make at the time from the course selection
    * Discussion about field for if people are open for matching 
  * Is there a way for future expansion to having buddy groups 
  * API we require
    * Get pair
  * What is their distinction to communication team? I.e. what do they handle beyond the obvious? 
  * Push up swagger priority
  * Create future issue for buddy groups
* Discussions with communication team:
  * Group chat threads (people enrolled in the same paper)?
* Active now info - ask which team



# 🗓️ 12th March (Users Team)

**Time:** 12:30pm - 01:30pm

**📃 Agenda**

Potential OAuth Workflow

<img width="635" alt="image" src="https://user-images.githubusercontent.com/39754888/159107968-f976c334-d036-4671-a17c-04515b75672d.png">

* Frontend
  * Discuss alternatives for creating the authentication middleware, based on what the backend team has decided on what to use (e.g. Google, or Email/Password)
  * Final UI will also depend on what authentication methods we are using.
  * Create issues and assign them.
  * Get the basic sense of how we would be coding for example components, to maintain the integrity of code. 
  * Is the UI for importing an initial timetable part of the User registration flow? - need to confirm with another team
    * Probably the timetable team
* Backend
  * How to store timetable information for users?
  * Create issue for adding user functionality: UserController, UserService, UserRepository, User Entity, UserDTO
  * Create issue for backend login/authentication functionality

**🖋️ Notes**

* Discussed the general flow of what the Authentication process may look like.
  * Everyone was happy with the general flow but we may tweak the process at later stages.
  * Summary of the process: 
    * Oauth (No email password)
    * Backend
      * https://www.callicoder.com/spring-boot-security-oauth2-social-login-part-1/ 
      * Use JWT instead of storing a cookie inside database
    * Frontend
      * https://dev.to/sivaneshs/add-google-login-to-your-react-apps-in-10-mins-4del 
    * Profile images
      * Auto setup a random image
      * Upload image is a nice to have
    * Add introduction page
* Auth in frontend
  * Context or Hooks (Auth Middleware)

**💻 Action Points**

* Talk with the Timetable team regarding the flow of the timetable upload, and whether that's part of the Login stage.
* Brush up the UI so that we remove all username/password fields.
  * Implement the UI on the weekend after creating the issues.



# 🗓️ 11th March (Timetable Team)

**Time:** 05:00pm - 06:00pm

**📃 Agenda**

* Frontend meeting recap
* Backend meeting recap
* Screens
* Input method/s for Timetable
* Create Issues

**🖋️ Notes**

* Front end
  * How to upload files or the calendar
  * The homepage is increasing our scope too much?
    * Just lay it out columns of your class
    * Not a calendar??
    * Yes out of scope - maybe nice to have
* Backend
  * Store the files?
    * Might need to store it temporarily?
    * Store it in a random folder :>
    * Some kind of file upload thing 
  * Or we need post a ics download link
    * and download in backend
* Recap of technologies in backend meeting
* How to represent timetable?
  * 7 day week?
  * Just having an upload method with calendar file (or link ics)
  * Look into how ics represents timetable
  * Look into Java? or Node? module to process ics files
* Have a list of courses 
  * Might need to auto generated courses by timetable
  * We don’t need to know the time of their courses 
* Looking into ICS files
  * Timezone information, there each events in the ics file
  * We probably don’t care about splitting people by streams (just need course name)
  * Might need to detect which semester this is?
* Display timetable?
  * Change name to courses, calendar out of scope
* Upload Timetable
  * Instructions on how to get file
  * Upload file button?
  * URL option

**💻 Action Points**

* Need to talk to other teams e.g pairing team how stuff work
  * Scheme etc
* Decide how to take in the timetable file and process it to extract information
* Communicate between user and timetable teams to decide how to store user data, including courses they take
* Investigate how to upload .ics file on the frontend
* Create a basic page for uploading timetable



# 🗓️ 11th March (Backend Team)

**Time:** 12:00pm - 01:00pm

**📃 Agenda**

* Go over and approve created issues
* Go through current setup
* Decide on database
  * H2 (memory, no consistency)
  * mySQL docker (consistent data)
* Setup swagger?
* 3rd party Auth, self-created Auth 
* Start creating any new issues

**🖋️ Notes**

* All the current issues reviewed
  * Created README #16
  * Add Code Owners #15
  * Decide on database implementations to use #13
  * Add meeting minutes to the wiki #11
* Went through the current github repo
* Decided to stick with h2 for now and start developing the backend, at a later point change the database to be mysql
* Authentication:
  * Will give thought about 3rd party or self created in the coming meetings
* Endpoint prefixes for the team it is for
* Swagger would be useful if we can use it, seems to only need annotations for endpoints to be visible, unsure about the exact requirements to * get it implemented and running, this will need to be investigated
* Issues to create
  * Setup database/persistance manager - Flynn
  * Low priority change database to mySQL
  * Investigate implementing swagger - Eric 
* OWNERS
  * Will it cause trouble when the teams migrate and a new team comes on
  * Documentation would be needed to clarify this process if we have specific teams and if it is not clear which team the certain subdirectory belongs to
* Going ahead with option 2 (specific subdirectories with owner files related to teams) + a bit of option 3 for shared directories 

**💻 Action Points**

* Test repo/server works
* Have team meetings decide issues
* Issues assigned to go off and be done 



# 🗓️ 10th March (Frontend Team)

**Time:** 10:00am - 11:00am

**🖋️ Notes**

* Team went through the Login prototype to get suggestions to improve the layout, and just see what other people think about it.
  * Discussion between light vs. dark variants and what we want.
* Discussing the flow of the application (how the end-user will move from the login/register phase to the actual application), how to input the timetable.
  * (calendar vs. manual input)
* We should collaborate to make sure the colours are coherent with each other
* The five screens we are going to have are Timetable,Match DMs, Threads, Profile.
* Decide on how the users will be able to re-import their classes once their account has been created.

**🖋️ Notes**

* Prototype out the other pages like calendar, settings - Subteams
  * Other pages already look pretty nice like the chats page.
* Setup the react application along with ESLint, testing setup - Shrey
* Upload the react tutorials with the group - Jess
* Work out the users team: global state - Users team
* Testing documentation upload - Shrey
* Split into nice to have / required list - Subteams
* Suggest colours on the Figma file by tonight 5pm
* Poll to decide colours by midnight - Jess



# 🗓️ 10th March (Messaging Team)

**Lead:** Lilly

**Absent:** Ibrahim

**📃 Agenda**

* Wants & Needs/Nice to Haves
* Features & UI
* Addition of Issues

**🖋️ Notes**

* Immediate Needs: 
  * Page/screen for messaging 
  * URL/address: ../message/id/
  * Person search
  * Pairing screen
  * Messaging functionality itself 
  * Navigation bar
* Wants/Nice To Have:
  * Same course thread
  * Message search
  * Delete conversation 
  * Unmatch conversation (it’s like Tinder)
  * Sending media (images, video, gifs etc.)
  * Hide sidebar 
  * Sent and read symbol for message
  * Filter by course
* Do we want to be able to find multiple buddies at one?
* Issues Setup Library:
  * Material UI
  * React Router
* Issues Component:
  * Course card component 
  * Chat bubble component
  * Chat list component
  * Chat input component
  * Navigation bar component 
  * Search bar component
  * Loading component 

**💻 Action Points**

* Inform the pairing team that the user should be able to pair up with a certain paper
* Can they find a buddy for multiple papers
* Talk to user team about gender
* Set up meeting w BE team around API/functionality of features
* Creating issues 
* Issues Setup Library: (Done this by Friday)
  * Material UI - Setup Material UI - Danil
  * React Router - CZ
* Issues Component: (Write issues)
  * Course card component - Steph
  * Message bubble component -Steph
  * Chat list component - Danil
  * Chat input component - SV
  * Navigation bar component - SV
  * Search bar component - Lilly
  * Loading component - Lilly
  * Popup component -Kirsty
  * Pairing Screen -Kirsty
  * Chat page - Kirsty
  * Next meeting Saturday 4 PM



# 🗓️ 10th March (Pairing Team)

**Time:** 10:30am - 11:30am

**📃 Agenda**

* Go over plan for pairing team over the next few days

**🖋️ Notes**

* All at a similar level for backend 
* Tech to look into, Spring, Maven, Junit, 
* Databases:
  * MySQL
  * PostgreSQL
  * MongoDB
* Look into Spring project
* Create a backend template

**💻 Action Points**

* Look into backend concepts
* Think about what sort of data we may want for pairing
* Think about the type of pairing we are doing
* How do these map to endpoints
* Flynn to start setting backend structure



# 🗓️ 8th March (Full Team)

**Time:** 05:00pm - 06:00pm

**Lead:** Flynn Fromont

**📃 Agenda**

* Talk about previous tasks

**🖋️ Notes**

* Shreya and Arathi went through the Contribution and Code of Conduct markdown files they worked on, so the group members are aligned on what guidelines have been put in place.
  * We made subtle changes to these files from some group suggestions.
* Went through the issue labels which have been made to see if anyone has any new suggestions.
  * Blocked status needs to include a reference to the issue that it blocks so we have a reference and nothing is left to interpretation.
* We went through the shortlisted projects so that we can decide on the final idea.
  * Class Buddy Match was selected using a Discord poll.
  * Discussed whether we want to create an Android application using Java, or a progressive web application.


**💻 Action Points**

* Create poll strong preference/idc for backend/frontend
* Create a poll for team preferences/idc
* Create a poll if you are willing to be team lead
* Any document work that needs changes to be done
* Shrey clarify if we are allowed 2 repositories



# 🗓️ 3rd March (Everyone)

**Time:** 10:00am - 11:00am

**Lead:** Flynn Fromont

**📃 Agenda**

* Introductions (Name/Degree, no pressure for fun facts)
* Set weekly team meeting/update time
* Choose a group name
* Decide on how we want to manage things
  * Maybe split into sub-teams, otherwise action point
  * Team structure
  * Time to respond/review
* Agree on project language
* Discuss project ideas
* Discuss project workflows (anything not finished during meeting, to be continued async in discord, or set as a task)
  * How we want PR reviews to work - based on what we decide in the meeting, I can change the repository settings so branches can’t be merged into main without the required number of PRs.
  * PR templates, 
  * Decide on issue labels
  * Code comment conventions
  * Conventions for branch and PR naming
  * Configuration for tools like ESLint, Prettier etc., if we are working with JS/TS

**🖋️ Notes**

Example of a possible leadership structure. It could potentially be tweaked to have five teams of four people each.

<p align="center"><img src="https://user-images.githubusercontent.com/39754888/156902554-ab21efe8-b708-4770-b4e2-2d3662ad7d6c.png"/></p>

* Decided on having one large meeting every *Tuesday (5-6pm)* because everyone is able to make it at that time, this meeting will probably just be used for the high level details about the project. On another note, we are going to have meetings within our smaller teams as well to talk about the more technical aspects of the project.
* The structure suggested above might work well because this is obviously a large group project, and having smaller teams will make it easier for collaboration to a certain extent (in terms of PRs etc.)
  * There was a small conversation about the need of having an overall lead in our team.
* With regards to the language, we are going to create a poll about who is taking the MERN course because it will help decide whether we want to use JS or not. A point was raised that since Java is common between SE and CS, it might be a better option.
* All people that gave project ideas ran through more details about the projects, so we can decide easily.
  * There was a spontaneous idea of creating an Akinator type of project for diagnosing things like ADHD etc, or a clone of Wordle with extra features, or a better version of SSO that solves some of the current problems.
  * To choose an idea as a group, we will make a poll where everyone gets three votes, and this will help reduce the options to 3-4.
* Discussion about some important tasks like creating issue labels (Sane GitHub Labels | by Dave Lunny | Medium), and writing documentation in the GitHub repo such as the OWNERS file, code of conduct etc.
* Finally, decide on the action points (what needs to be done until the next meeting), and assign them to people.

**💻 Action Points**

- Poll to decide project ideas for team (Deadline Saturday) (Flynn)
- Announcement of deadlines (Flynn) 
- Poll of comfortable technologies (Deadline Saturday) (Flynn)
- Scheduled message for daily updates (Lilly)
- Add detail to the final ideas + mention how it will be split between 20 people (Kirsty)
- Poll of who is taking 750 (MERN Stack) (Flynn)
- Contact the last two team members (Jess)
- Start Creating the code of conduct (Shreya)
- Start Creating the contributing guide (Arathi)
- Creating the owners file (Yulia)
- About code owners - GitHub Docs
- Create the issue labels (Shrey)
- Exporting meeting minutes into wiki (Shrey)
- Issue template + PR template (Shrey)

# 🗓️ 31 March (Everyone)

**Time:** 19:00

**Present:** Chris, Kimsong, Miller, Minxing, Adam, Trinh, Xiaoqi, Yu Chen, Ethan

**Apologies:** Dave

**📃 Agenda**

* Discuss and catch up between frontend and backend teams

**🖋️ Meeting Minutes**

* Waiting on backend issue #52 to be merged for frontend team
* Do some TDD - write some test cases for frontend
* Backend test cases could do with a little more
* Aim for 80% code coverage with test cases
* Search functionality is front end based
* Add notification system for chat - issue exists in backend but not frontend (not yet implemented, low priority)
* No other issues between frontend and backend other than #52
* Project demo - briefly demonstrate new functionalities and improvements added in A2
  * Backend improvements can still be discussed even if it doesn’t show in frontend
* Issue of showing specific buddies in the backend complete but not sure what it achieves
  * in presentation: some features that have been implemented for group chat functionality but due to time constraints, we weren’t able to complete it.
* Presentation:
  * Have one person from frontend do entire demo
  * Backend contribution can be shown in the overview 
  * Overview of frontend + backend, then demo covers combination of both
  * Miller to do introductory slides and Yu Chen to do app demo
* Planned out presentation powerpoint together to set up basic structure
  * Decided to work on it in our own time

**💻 Action Points**

- Work on powerpoint presentation - in the shared drive
- Continue to work on issues	

# 🗓️ 3 April (Everyone)

**Time:** 17:00

**Present:** Chris, Kimsong, Miller, Minxing, Adam, Trinh, Xiaoqi, Yu Chen

**Apologies:** Dave, Ethan

**📃 Agenda**

* Presenting the demonstration on Monday the 4th April