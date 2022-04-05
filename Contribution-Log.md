This page contains the information of each contributor's contributions to this project.

### Timetable

| Name                     | Contributions                                            |
|--------------------------|----------------------------------------------------------|
|Jessica Fenwick (Lead)|<li>Allocated Subteams based on preferences</li><li>Set up when2meets for all full and subteam groups</li><li>Lead Subteam Meetings</li><li> Created Issues discussed in subteam meetings</li><li>Researched file uploads using React</li><li>Worked on UI Designs for Upload and Courses Pages</li><li>Presented Future Work to class</li>|
|Arathi Biju|<li>Created UploadPage component on front-end</li><li>Created CoursesPageCard and BuddyCard component on front-end courses card</li><li>Implemented testing for UploadPage, CoursesPageCard and BuddyCard components</li><li>Linked timetable upload on frontend to backend endpoints</li><li>Fix uri encoding in backend endpoint</li><li>Contributing guidelines in front-end and back-end repo</li><li>Added wiki pages for Wireframe designs and MVP outline</li><li>Issue creation</li>
|Thomas Holster|<li>Initial timetable endpoint</li><li>Unit testing for .ics parsing</li><li>Calendar url submission endpoint</li> |
|Do Hyun Lee|<li>Implementation of initial .ics file parser</li><li>Testing for initial .ics file input parsing</li><li>Issue creation for timetable backend</li><li>Created Backend Structure Wiki</li>

### Communication

| Name                     | Contributions                                            |
|--------------------------|----------------------------------------------------------|
|Eric Stuart (Lead)| <li> Setup swagger implementation for documenting endpoints</li><li> Setup Socket.IO library implementation and a basic event to test the implementation</li><li>Helped with setup of the communication data models</li><li>Small changes and additions to the future works and Socket.IO wiki pages</li> |
|Pooja Patel|<li> Implement API specifications for Endpoints</li><li> Changing Swagger UI dependency from Spring-fox to Springdoc</li><li> Created common code conventions wiki</li>|
|Nicholas Bates| <li>Implement SocketIO events for sending and receiving user chat messages </li><li>Manage user subscriptions to live chat events</li><li>Remove unnecessary classes and other Socket related cleanup </li> |
|Jenny (Tyler) Wang| <li>Setup communication data models + database classes etc (helped by Eric)</li><li>Initial API specifications/endpoint logic classes</li><li>Backend APIs wiki</li> |

### Pairing

| Name                     | Contributions                                            |
|--------------------------|----------------------------------------------------------|
|Flynn Fromont (lead)|<li>Setup group discord</li><li>Chaired full team meetings</li><li> Setup initial Backend Spring-boot project</li><li>Created the matchBuddy endpoint </li><li>Managed Pairing team issues</li><li> Created the course & student-course entities/table </li><li>Fixed swagger dependency issues</li><li> Created the method to create courses and population then with students when they add their calendar </li><li> Setup github actions for automatic build/test on build </li><li> Created mock data to load on server startup for demonstrations </li><li> Refactored and removed unused code </li><li>bug fixing and test creation mainly for PairingController & Course (timetable) integration tests </li><li>Created backend-devops wiki page</li><li>Performed demonstration to class</li> |
|Raymond Li| <li>Buddies matching algorithm design and documentation</li><li>Initial implementation and unit tests of addBuddy method</li><li>Created backend entity design wiki page</li>|
|Shreya Singaraju|<li>Added Code of Conduct for both repositories</li><li>Created the removeBuddy endpoint</li><li>Removed unused code</li><li>Created Architecture-Diagram wiki page</li> |


### Messaging

| Name                     | Contributions                                            |
|--------------------------|----------------------------------------------------------|
|Lilly Zhang (lead) | <li>Created loading component for the front end</li><li>Created pairing popup component for front end</li><li>Connected loading and pairing component together for full popup component</li><li>Connection of popup with the pairing page</li><li>Unit testing for loading and popup screen</li><li>Setup for common shared courses</li><li>Frontend Structure wiki page</li><li>Leading meetings</li> |
|Kirsty Gong| <li>Created the profile badge for frontend</li><li>Created course card component for the pairing page </li><li>Created the pairing page and implemented the course selection function for pairing</li><li>Unit testing for frontend components</li><li>Connect pairing page to its require API</li><li>Contributed to the Wiki pages</li> |
|SV Singh	| <li>Created the dialogues list component</li><li>Created the user search component</li> <li>Set up github actions for continuous testing on the frontend</li><li>Created the DevOps wiki page for frontend</li> <li>Created API stubs on the frontend</li><li>Implemented API functions used on the frontend</li> <li>Created unit tests for dialogues list and user search</li><li>Fixed bugs in component tests</li> |
|Stephy Yu|<li>Created MessageBubble component</li><li>Created ChatHeader component</li><li>Organised Chat Page</li><li>Unit Testing of created frontend components</li><li>Created Frontend Testing Infrastructure Wiki Page</li> |
|Danil Linkov|<li>Material UI initial installation and set up for the project</li><li>Created ChatListItem and ChatList components</li><li>Created ChatInput component</li><li>Socket.io client installation and initial set up</li><li>Created Socket.io event listeners and broadcasters</li><li>Unit testing of created frontend components</li><li>Created Socket.io wiki page documentation</li>|
|Cheng-Zhen Yang|**Frontend Teams:**<br/>*Messaging Team*<li>Created the navigation component for the frontend</li><li>Created the chat detail component for the frontend</li><li>Created the chat context for the frontend</li><li>Connect the pairing and popup to the backend for the frontend</li><li>Connect the chat page to the backend for the frontend</li><li>Refactor Socket IO context for the frontend</li><li>Setup Navigation throughout pages for the frontend</li><li>Fix Socket IO connection with backend for the frontend</li>*Timetable Team*<li>Propose Timetable Wireframe design on Figma</li><li>Route Timetable pages with flow for the frontend</li>*User Team*<li>Fix Google OAuth2 connection with backend for the frontend</li><br/>**Backend Teams:**<li>Create CORS and CSRF config for the backend</li>*Timetable Team*<li>Create getCourses and getCourse endpoint for the backend</li>*Communication Team*<li>Create getChatList endpoint for the backend</li><li>Create Message Repository for the backend</li><li>Created Online Event Logic for Socket IO in the backend</li><li>Connect Socket IO to spring-boot startup for the backend</li><li>Refactor Socket IO to use JWT token for the backend</li>*User Team*<li>Refactor Buddies entity to support multiple buddies for the backend</li><li>Refactor Endpoints to use Auth Interceptor for the backend</li><li>Fix Swagger Documentation for Auth for the backend</li><br/>**UI and Design:**<li>Propose Wireframe design on Figma</li><li>Propose Socket IO Events Design</li><li>Design Base UI Components on Figma</li><li>Design Pairing Page on Figma</li><li>Design Chat Page on Figma</li>|



### User

| Name                     | Contributions                                            |
|--------------------------|----------------------------------------------------------|
|Shrey Tailor (Lead)| <li>Created project organisation and both repositories (added branch protection) </li><li>Setup initial React project with relevant tooling (ESLint, Prettier, Jest)</li><li>Created the issue labels</li><li>Automation for PR and issue templates</li><li>Created the `Carousel` component</li><li>Refactored and integrated `Settings` component, adding backend calls so `pairingEnabled` updates</li><li>Migrated all meeting minutes to the wiki</li><li>Created the Issue Labels wiki page</li><li>Created the Authentication Flow wiki page</li><li>Implemented frontend authentication context</li><li>Implemented protected routes and Axios request middleware</li><li>Figma prototype for the Login page</li><li>Presentation: overview of technologies used</li> |
|Dhvani Shah| <li>Created Figma mockups for the login page.</li><li>Set up Google OAuth on Google Developer Console.</li><li>Created login button component with OAuth functionality </li><li> Unit testing of Login Button</li><li> Implemented the Login screen with Carousel component and the Login Button </li><li>Implemented the Pairing Button component on the Settings Screen</li><li>Unit tested the pairing button component</li><li>Contributed to the Wiki pages</li>|
|Jafar Maash|<li>Implemented login endpoint in backend for users to sign in with google in order to register on the app</li><li>Implemented HandlerInterceptor to pre-handle HTTP requests and authenticate them before carrying out operations</li><li>Implemented backend token logic</li><li>Implemented retrieval of users by ID in database</li><li>Initialised creation of the backend README</li>|
|Yulia Pechorina|<li>Added CODEOWNERS for the backend repository</li><li>Implemented initial user backend setup - repository, service, controller</li><li>Implemented user endpoint to retrieve user by id</li><li>Implemented endpoint to enable/disable pairing for a user</li><li>Implemented endpoint to validate JWTs</li><li>Added buddy count to to User DTO</li>|



### Team 5

| Name                     | Contributions                                            |
|--------------------------|----------------------------------------------------------|
|Kimsong Lor| <li>Implemented endpoint to get buddies in a course</li><li>Implemented endpoint to upload timetable .ics file</li><li>Implement endpoint to delete conversation between users</li><li>Created issues for the backend repository</li><li>Updated the wiki with all relevant updates such as newly implemented endpoint</li>|
|Yu Chen Dong| <li>Added submission button on upload timetable popup</li><li>Restricted file upload to .ics file</li><li>Restricted file upload to one file, new files will override</li><li>Did the app demo</li>|
|Xiaoqi Chai| <li>Added “No more matches” in pairing popup</li><li>Added “No buddy found” notice</li><li>Added  Timetable Upload popup</li>|
|Christopher Alba| <li>Added search functionality for chat</li><li>Helped team members get started with issues and any technical difficulties they have</li><li>Organized team meetings and agendas</li><li>Helped people get setup with the repositories from team 1</li><li>Actively reviewed all pull request and responsible for merging them in</li>|
|Hyung Park| <li>Added "No buddy found" notice in pairing page when no buddy was found for pairing.</li><li>Fixed the gap between course cards being clickable and thus incrementing the selected course card.</li>|
|Mining Miao| <li>Implemented endpoint for search function in chat page</li><li>Added unit test for search function endpoint</li><li>Reviewed, and approved PRs</li><li>Created issues for the backend repository</li>|
|Trinh Vo| <li>Added styles to the timetable upload page</li><li>Reviewed and approved pull requests</li>|
|Dave Shin| <li>Implemented the endpoint for unblocking users</li><li>Added tests for testing blocking and unblocking of users</li><li>Reviewed, commented and approved pull requests</li>|<li>Created issues for the backend repository</li><li>Contributed towards the wiki</li>
|Qunzhi Zhou| <li>Added styling to the courses page card component</li><li>Linked the file input on the frontend to API endpoint on click of submit button</li>|