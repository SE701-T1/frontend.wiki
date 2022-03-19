# 🗓️ 11th March (Backend Team)

**Time:** 12:00pm - 01:00pm

**Lead:** -

**Absent:** -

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

# 🗓️ 10th March (Pairing Team)

**Time:** 10:30am - 11:30am

**Lead:** -

**Absent:** -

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

# 🗓️ 3rd March (Everyone)

**Time:** 10:00am - 11:00am

**Lead:** Flynn Fromont

**Absent:** -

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