Sprint 1 of the HealthHeroes project encompasses implementing the profile page. This page presents the Inception Model for the sprint.
## Requirements
### Backlog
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

## Effort Estimate
### Story point effort estimate
We used planning poker in class and in team meetings to decide/ come to an agreement on how we wanted to implement the user stories. This was our scale: big number cards mean that you are overwhelmed, little numbers mean that you agree/understand.
|**Story points/Subscreens**|**Complexity**|**Obj Points**|**Notes/Justification**|
| ------------- | ------------- | ------------- | ------------- |
| Create Profile | Medium | 2 | Create a user profile and manage character/Fairly simple, but multiple elements to implement |
| View Character | Simple | 1 | Displays your character that you are playing with//It is simple because we would just have to portray one element |
| Screen Total | | 3 | Total object points for the screens |

## Technology Plan
|**Technology**|**Experience Rating**|
| ------------- | ------------- |
|**Phone App Technologies**||
|iOS|Tutorial|
|**Health App Integration**||
|Samsung Privileged Health|None|
|HealthKit(Apple)|None|
|**Application & Web Development**||
|Javascript|Moderate|
|Typescript|Small Scale|
|Java|None|
|JQuery Mobile|None|
|Bootstrap Framework|None|

## Risk Analysis

|**Risk**|**Mitigation**|
| ------------- | ------------- |
| Limited experience developing mobile apps. | Schedule for and work through online tutorials likely on YouTube. |
| Time for the developer to work on the project is limited due to the demands of their class schedule. | Work on time management and make use of a planner to allocate time wisely to work on the project. |
| Security Weakness causes system failure. | 1) Deploy Architectural Risk Analysis during each phase. 2) Develop a penetration testing plan. |

## Architecture for Sprint 1
![architecture_for_sprint_1](https://github.com/DUCS-SE/HealthHeroes/assets/123134820/e6585e09-5498-424c-aad3-a17d072c7062)
