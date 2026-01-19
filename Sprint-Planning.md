# Ritual explanation
During Sprint Planning, the team sets a Sprint Goal based on the product vision and feedback from the last demo. Then, the Product Owner selects items from the Product Backlog that should be completed in this sprint, forming the Sprint Backlog. After that, the developers review the backlog and choose the tasks they will work on during the sprint, making sure the goal is achievable and the work is evenly distributed.

# Sprint 1
Goal: Deliver an initial digital robot simulation and launch the project with a functional home page.
## Sprint backlog
| Title | URL | Assignees | Estimate | Issue Type | Priority | Epic |
|------|-----|----------|----------|------------|----------|------|
| Prepare and initialize the microservices for the app’s backend | https://github.com/Where-s-Serj-TSTWR-Team-5/service-user/issues/1 | Ruben-RMU | 12 | Feature | Must have | Initialize |
| Initialize the Plants microservice | https://github.com/Where-s-Serj-TSTWR-Team-5/service-user/issues/2 | Ruben-RMU |  | Feature | Must have | Plant |
| Initialize the Events microservice | https://github.com/Where-s-Serj-TSTWR-Team-5/service-user/issues/3 | Ruben-RMU |  | Feature | Must have | Event |
| Initialize the Users microservice | https://github.com/Where-s-Serj-TSTWR-Team-5/service-user/issues/4 | Ruben-RMU |  | Feature | Must have | User |
| The system shall support at least two microservices and a gateway | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/2 |  |  |  | Must have | Initialize |
| Create | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/100 |  |  |  |  |  |
| As a system administrator I want an API gateway set up to handle all incoming requests for the app so that the backend services can be accessed securely and consistently through a single entry point. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/57 | JP076FIN | 10 |  | Must have | Initialize |
| As a developer, I want to have unit tests for the already built features, so that I can ensure existing functionality works correctly | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/66 | JP076FIN | 2 | CI/CD | Must have | Initialize |
| Create a digital twin | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/56 | NMarcell0001, Ruben-RMU | 16 | Feature | Must have | Robot |
| Get the robot document approved | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/59 | NMarcell0001 |  | Documentation | Must have | Robot |
| As a Product Owner, I want to prepare for the first Sprint Planning by setting up the GitHub board and adding the key requirements, so that the meeting can start smoothly and we can choose items from the product backlog. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/125 | MiguelBrugge-HZ | 2 | Documentation | Must have | Initialize |
| The technology will be based on Sveltekit for the frontend and NodeJS/Express for the backend | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/1 |  |  |  | Must have | Initialize |
| Import the real life Food Forest into UE | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/60 | NMarcell0001, Ruben-RMU |  | Feature | Must have | Robot |
| Create the pipeline diagram for CIN | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/98 | Kaloyand22 | 3 |  |  |  |
| As a developer, I want to have a branching model that supports collaboration, multiple feature development, multiple releases, and hotfix scenarios, so that we can organize our code changes and reduce conflicts. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/67 | Kaloyand22 | 9 | CI/CD | Must have | Initialize |
| As a developer, I want a pipeline to be chosen, so that the appropriate CI/CD process runs automatically for my code changes, ensuring consistent builds, tests, and deployments. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/63 | khat0007, MiguelBrugge-HZ | 1 | CI/CD | Must have | Initialize |
| As a developer, I want to create a new high-fidelity, mobile-first design for this app and turn it into a prototype, so that we can validate the user experience and gather feedback before development. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/3 | khat0007, MiguelBrugge-HZ | 14 | Design | Should have | Initialize |
| As a developer, I want to create a high-fidelity home page, so I can prototype it and gather feedback. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/6 | khat0007, MiguelBrugge-HZ | 2 | Design | Should have | Initialize |
| As a developer, I want to prototype the full high-fidelity wireframe, so I can validate the complete user experience before development begins. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/12 | khat0007, MiguelBrugge-HZ | 2.5 | Design | Should have | Initialize |
| As a developer, I want to create a survey for the prototype, so I can validate design assumptions and identify areas for improvement. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/11 | khat0007, MiguelBrugge-HZ | 0.5 | Documentation | Should have | Initialize |
| As a developer, I want to create a high-fidelity leaderboard page, so I can prototype it and gather feedback. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/10 | khat0007, MiguelBrugge-HZ | 1 | Design | Should have | Initialize |
| As a developer, I want to create a high-fidelity rewards page, so I can prototype it and gather feedback. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/9 | khat0007, MiguelBrugge-HZ | 1 | Design | Should have | Initialize |
| Create the GitHub wiki with meeting notes, team roles, and an about-the-project section | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/4 | khat0007 | 4 | Documentation | Should have | Initialize |
| As a developer, I want to create the GitHub Wiki structure, so that the documentation is organized and easy for the team to navigate. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/94 | khat0007 | 1 | Documentation | Must have | Initialize |
| As a developer, I want to create a high-fidelity events page, so I can prototype it and gather feedback. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/8 | khat0007, MiguelBrugge-HZ | 1 | Design | Should have | Initialize |
| As a developer, I want to create a high-fidelity plants page, so I can prototype it and gather feedback. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/7 | khat0007, MiguelBrugge-HZ | 1 | Design | Should have | Initialize |
| As a developer, I want to configure an Incoming Webhook in Microsoft Teams, so that GitHub actions can send automated notifications to our selected Teams channel. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/120 | MiguelBrugge-HZ | 2 | CI/CD | Must have | Initialize |
| As a developer, I want to brainstorm the design as low-mid fidelity wireframes, so I can quickly visualize ideas, and communicate the design to the team before creating the prototype. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/5 | khat0007, MiguelBrugge-HZ | 1.5 | Design | Should have | Initialize |
| Learn, Test and Prepare the virtual environment for the Scenario | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/61 | NMarcell0001 |  | Design | Must have | Robot |
| Initialize the Rewards microservice | https://github.com/Where-s-Serj-TSTWR-Team-5/service-user/issues/5 | Ruben-RMU |  | Feature | Must have | Reward |
| Add dummy data to the databases | https://github.com/Where-s-Serj-TSTWR-Team-5/service-user/issues/6 | Ruben-RMU |  |  |  | Initialize |
| Find the appropriate tool | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/101 | NMarcell0001 |  | Design | Must have | Robot |
| Model the robot | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/102 | NMarcell0001 |  | Feature | Must have | Robot |
| Attach a sensor(s) to the robot and make it work | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/103 | NMarcell0001 |  | Design | Must have | Robot |
| Make a model that identifies whether an object is X or Y | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/104 | NMarcell0001 |  | Design | Must have | Robot |
| Receive Camera output and be able to analyze the images | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/105 | NMarcell0001 |  | Feature | Must have | Robot |
| Fix bouncing wheels | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/117 | NMarcell0001 |  | Bugfix | Should have | Robot |
| Connect the model to the camera output | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/123 | NMarcell0001 |  | Design | Must have | Robot |
| Plants Unit Test | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/126 | JP076FIN | 6 |  | Must have |  |
| Test prototype | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/159 | Kaloyand22 | 4 |  |  |  |
| Work on document | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/226 | Kaloyand22 | 3 |  |  |  |


***

# Sprint 2
Goal: Begin building the robot and enable checking the status of the plants, using mock data to check their health.
## Sprint backlog
| Title | URL | Assignees | Issue Type | Priority | Epic |
|-------|-----|----------|------------|----------|------|
| As a developer, I want the backend to be linked to the frontend so I can work with real-time data | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/139 | Ruben-RMU | Feature | Must have | Initialize |
| The system shall allow users to delete plants they manage | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/8 | JP076FIN | Feature | Should have | Plant |
| The system shall allow users to create new plants | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/6 | JP076FIN | Feature | Should have | Plant |
| Remove old boilerplate code from pages that should be empty | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/17 | MiguelBrugge-HZ | Hotfix |  |  |
| Fix gateway proxy target and path duplication for all gates | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/154 | MiguelBrugge-HZ | Hotfix |  | Initialize |
| Add CORS to all services, so the browser no longer blocks requests | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/153 | MiguelBrugge-HZ | Hotfix |  | Initialize |
| .env ports configurations are not aligned with gateway | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/151 | MiguelBrugge-HZ | Hotfix |  | Initialize |
| As a developer, I want to update the retrospective notes in the Wiki so that the team can track what went well and what needs improvement. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/96 | khat0007 | Documentation | Must have | Initialize |
| Make the app’s home page following the prototype | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/2 | Kaloyand22 |  | Must have | Initialize |
| Consult and secure funding for the robot | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/55 | NMarcell0001 | Documentation | Must have | Robot |
| Ensure funding | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/58 | NMarcell0001 | Documentation | Must have | Robot |
| As a developer, I want to set up the backend project structure so that all microservices are consistent with eachother and are easy to work with. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/79 | Ruben-RMU | Feature | Must have | Initialize |
| Set up the Jetson Orin Nano | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/108 | NMarcell0001 | Documentation | Must have | Robot |
| Implement plant recognition | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/111 | NMarcell0001 | Feature | Must have | Robot |
| As a developer, I want the API Gateway to return consistent error responses so that clients receive clear and predictable feedback when something goes wrong. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/127 | JP076FIN |  | Must have |  |
| Gather data for the model | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/129 | NMarcell0001 | Documentation | Must have | Robot |
| Create a model and a train/validate/test pipeline | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/131 | NMarcell0001 | Design | Must have | Robot |
| Create Data Flow Diagram for Reward service | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/141 | Kaloyand22 | Documentation |  |  |
| Improve the pipeline & model | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/132 | NMarcell0001 | Design | Must have | Robot |
| Incorporate the model & Camera into the Jetson Orin Nano | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/133 | NMarcell0001 | Design | Must have | Robot |
| Learn how the Jetson works | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/135 | NMarcell0001 | Documentation | Must have | Robot |
| Sprint 2 retrospective | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/145 | JP076FIN, Kaloyand22, khat0007, MiguelBrugge-HZ, NMarcell0001, Ruben-RMU | Documentation |  |  |
| Sprint 2 planning | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/146 | JP076FIN, Kaloyand22, khat0007, MiguelBrugge-HZ, NMarcell0001, Ruben-RMU | Documentation |  |  |
| Week 2 Coaching session | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/149 | JP076FIN, Kaloyand22, khat0007, MiguelBrugge-HZ, NMarcell0001, Ruben-RMU | Documentation |  |  |
| As a developer, I want to create a UCD of the events, so I can understand user needs and design the event features accordingly | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/75 | khat0007, MiguelBrugge-HZ | Design | Must have | Event |
| As a developer, I want to create a UCS of the events, so I can clearly define how users interact with the system | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/76 | khat0007, MiguelBrugge-HZ | Design | Must have | Event |



***

# Sprint 3
Goal: Finish key features for plants, rewards, and events, and continue developing and testing the robot.
## Sprint backlog
| Title | URL | Assignees | Issue Type | Priority | Epic |
|-------|-----|----------|------------|----------|------|
| The system shall allow a user to transfer ownership of a plant to another registered user | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/9 | JP076FIN | Feature | Must have | Plant |
| Program the basics of the robot | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/109 | NMarcell0001 | Design | Must have | Robot |
| Implement collision avoidance & path following | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/110 | NMarcell0001 | Design | Must have | Robot |
| Field test of the robot | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/113 | NMarcell0001 | Documentation | Must have | Robot |
| As a developer, I want to configure basic routing for each microservice so that they can be accessed independently during development. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/80 | Ruben-RMU | Feature | Must have | Initialize |
| Build the physical robot | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/107 | NMarcell0001 | Design | Must have | Robot |
| As a user, I want the system to notify me when I have successfully redeemed a reward so I am confident my points were correctly used. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/54 | Kaloyand22 | Feature | Could have | Reward |
| As a user, I want the system to notify me when I earn points from completing an activity so I can track my progress in real time. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/53 | Kaloyand22 | Feature | Should have | Event |
| As a user, I want the system to deduct the appropriate number of points from my balance after I redeem a reward so my points total remains accurate. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/51 | Kaloyand22 | Feature | Must have | Reward |
| As an administrator, I want reward creation, editing, and deletion to be restricted to Green Office members so that only authorized users can manage reward content. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/47 | Kaloyand22 | Feature | Should have | Reward |
| As a Green Office member, I want to delete rewards so I can remove outdated or no-longer-valid options from the catalog. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/46 | Kaloyand22 | Feature | Should have | Reward |
| As a Green Office member, I want to create new rewards so that users have up-to-date and relevant options to redeem their points. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/44 | Kaloyand22 | Feature | Should have | Reward |
| As a Green Office member, I want to edit existing rewards—including their name, description, and point cost—so I can keep the reward catalog accurate and current. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/45 | Kaloyand22 | Feature | Should have | Reward |
| As a user, I want my point total to update immediately after an event is completed so I always see my current score. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/42 | Kaloyand22 | Feature | Should have | Reward |
| As a user, I want the system to maintain a history of points I’ve earned and spent so I can review my past activity. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/43 | Kaloyand22 | Feature | Could have | Reward |
| Create a user profile page | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/173 | Ruben-RMU | Feature | Must have | User |
| Implement /users/me endpoint and integrate current user fetching on the frontend to link to the users' profile page | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/190 | MiguelBrugge-HZ, Ruben-RMU |  |  |  |
| Ensure that plant detection works | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/177 | NMarcell0001 | Design | Must have | Robot |
| Fix update action not working on the home page | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/36 | MiguelBrugge-HZ |  |  |  |
| Add update controller and index for events and adding role validation | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/199 | MiguelBrugge-HZ |  |  |  |
| Create a new DFD lvl2 for events based on feedback from the teacher | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/218 | MiguelBrugge-HZ | Documentation |  |  |
| Create Leaderboard Page UI | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/33 | khat0007, MiguelBrugge-HZ | Feature | Must have | User |
| As a Green Office member, I want to be able to delete events, so I am able to cancel them. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/72 | khat0007, MiguelBrugge-HZ | Feature | Must have | Event |
| Create a delete event controller. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/180 | khat0007 |  |  |  |
| Fix events frontend | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/42 | khat0007, MiguelBrugge-HZ |  |  |  |
| As a user, I want the events to be user friendly, so that I have a good experience working with it. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/212 | khat0007, MiguelBrugge-HZ | Bugfix |  | Event |
| Create wireflow of the prototype for the Design Document | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/206 | khat0007, MiguelBrugge-HZ | Design |  |  |
| Delete and api call for events. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/30 | khat0007 |  |  |  |
| As a Green Office member, I want to be able to edit an event, so I am able to change the its information. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/73 | khat0007, MiguelBrugge-HZ | Feature | Must have | Event |
| As a project team, we want to build upon the outcomes of the previous Design Thinking phase so that our next phase is informed by validated insights and user needs. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/4 | Kaloyand22 | Feature | Must have |  |
| As a user, I want each reward to display its name, description, and point cost so I can understand what each reward offers and how many points it requires. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/49 | Kaloyand22 | Feature | Must have | Reward |
| Edit route for the events. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/172 | khat0007, MiguelBrugge-HZ |  |  |  |
| Create modal component with event edit form. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/25 | khat0007, MiguelBrugge-HZ |  |  |  |
| The system shall allow users to edit existing plant details | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/7 | JP076FIN | Feature | Should have | Plant |
| Sveltekit load serialization error for API calls | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/18 | MiguelBrugge-HZ | Hotfix |  |  |
| As a user, I want to be able to browse the events page, so that I can find an event I am interested in. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/15 | khat0007, MiguelBrugge-HZ | Feature | Must have | Event |
| As a Green Office member, I want to be able to create events, so I am able to gather attendees. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/71 | khat0007, MiguelBrugge-HZ | Feature | Must have | Event |
| Create route for the events. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/168 | khat0007, MiguelBrugge-HZ |  |  |  |
| Create modal component with event creation form. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/22 | khat0007, MiguelBrugge-HZ |  |  |  |
| Implement & Test real-time recognition from the Jetson | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/134 | NMarcell0001 | Documentation | Must have | Robot |
| Create a login page | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/166 | Ruben-RMU | Feature | Must have | User |
| As a HZ student, I want to be able to search events, so I can find them faster. | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/issues/21 | khat0007, MiguelBrugge-HZ | Feature | Should have | Event |
| Feature/delete event: Add delete event functionality | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/pull/181 | khat0007, MiguelBrugge-HZ | Feature | Must have | Event |
| Feature/delete event: Add delete event functionality | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/pull/31 | khat0007, MiguelBrugge-HZ | Feature | Must have | Event |
| feat: implement responsive leaderboard UI and connect to backend API | https://github.com/Where-s-Serj-TSTWR-Team-5/frontend/pull/35 | khat0007, MiguelBrugge-HZ | Feature | Must have | Leaderboard |
| As a developer, I want the tables to be relationally connected within a single database so that I can work with multiple entities simultaneously. | https://github.com/Where-s-Serj-TSTWR-Team-5/backend/issues/178 | MiguelBrugge-HZ | Hotfix | Must have | Initialize |

