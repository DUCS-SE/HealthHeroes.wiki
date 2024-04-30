Sprint 1 of the HealthHeroes project encompasses implementing the profile page. This page presents the Elaboration Model for the sprint.
## Requirements
### Sprint Backlog
|**Label**|**User Story**|
| ------------- | ------------- |
| Create Profile Page | As a _Player_ I want to create a profile page including my username/ screen name, number id, and birthday so that friends can find me. |
| Check My Current Character | As a _Player_ I want to check my current character from the profile page so I can see my progress. |

### Use Case Model
![use_case_sprint_1 (2)](https://github.com/DUCS-SE/HealthHeroes/assets/122952241/1ae8cc6a-5df2-4e86-9c3c-a93397059d06)

### Actor Details

| **User** | **Description** |
| ------------- | ------------- |
| Player  | A player is a person who uses the app to track their occasional workouts and gain points in game. |

### Abuse Cases

|**Security Risk**|**How**|
| ------------- | ------------- |
|Send a Script via a Reflected Attack| As an _XXS Agent_ I would like to entice a Player to click a link on web page or in a phishing email, which contains a malicious script. The script is reflected off the web server and back to the HealthHeroes Application in an error message.|
|Attack The Web Server| As a Server Attacker I want to exploit a vulnerability in the HealthHeroes mobile app and launch an attack on the HealthHeroes App’s web service.|

## Requirements Analysis
### Create Profile Page Story
_For Sprint 1, we will deal with a single simple profile. The functionality to cover more complex profile option may be implemented in later sprints._
### Object Analysis (Create Profile Page)
![objectanalysisse](https://github.com/DUCS-SE/HealthHeroes/assets/64157586/5218455f-d440-4c46-9eeb-ed992ad29d60)

### Check My Current Character Story
_Precondition:_ The user interface for viewing the character has been created in the Create Profile Page use case.
### Object Analysis (Check My Current Character)
![objectanalysisse2 (1)](https://github.com/DUCS-SE/HealthHeroes/assets/64157586/3cfadf6c-0a2d-4214-9824-5316ba028f97)

### Action Diagram(Send a Script via a Reflected Attack)
![action_diagrams](https://github.com/DUCS-SE/HealthHeroes/assets/123134820/01010b36-87e9-45dd-a38f-bc1ed385a3a6)

### Action Diagram(Attack The Web Server)
![action_diagram_attack_the_web_server_](https://github.com/DUCS-SE/HealthHeroes/assets/123134820/e6da9151-c5bf-4c5d-8141-f92e435aa38d)

## Design
### Elaboration Class Diagram
![elaboration_class_diagram](https://github.com/DUCS-SE/HealthHeroes/assets/123134820/f557da84-0d00-4bbf-a42f-935e86acc5db)



### Elaboration Architecture
![elaboration_architecture](https://github.com/DUCS-SE/HealthHeroes/assets/122952241/d5ee0220-79d6-496c-b400-dd70814aefc2)

## Sprint 1 Acceptance Plan
### Functionality Tested
_Create Profile Page Use Case_

After the completion of Sprint 1 the following functionality of the Create Profile Page Use Case will be implemented:
* The player will make a unique username, screen name, and birthday.
* The player will be able to be identified by username.
* In a later sprint, friends will be implemented: players can find their friends with unique usernames.

### Testing Methodology
An alpha test will be conducted by the developers to verify that each of the functionalities listed are implemented. For purposes of the test username: "aaa", screen name "hero", and birthday "01/01/1999" will be used. Most of the functionalities can be verified by visual inspection. Each element should be displayed with the appropriate title.