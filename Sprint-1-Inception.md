Sprint 1 of the HealthHeroes project encompasses implementing the profile page. This page presents the Inception Model for the sprint.
## Requirements
### Backlog
|**Label**|**User Story**|
| ------------- | ------------- |
| Create Profile Page | As a _Player_ I want to create a profile page including my username/ screen name, number id, and birthday so that friends can find me. |
| Check My Current Character | As a _Player_ I want to check my current character from the profile page so I can see my progress. |

### Use Case Model
![use_case_sprint_1 (1)](https://github.com/DUCS-SE/HealthHeroes/assets/122952241/d822ee7d-d3b2-40df-afcf-6e6bca07e39f)

### Actor Details

| **User** | **Description** |
| ------------- | ------------- |
| Player  | A player is a person who uses the app to track their occasional workouts and gain points in game. |

### Abuse Cases

|**Security Risk**|**How**|
| ------------- | ------------- |
|Send a Script via a Reflected Attack| As an _XXS Agent_ I would like to entice a Player to click a link on web page or in a phishing email, which contains a malicious script. The script is reflected off the web server and back to the HealthHeroes Application in an error message.|
|Attack The Web Server| As a Server Attacker I want to exploit a vulnerability in the HealthHeroes mobile app and launch an attack on the HealthHeroes App’s web service.|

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
![architecture_for_sprint_1](https://github.com/DUCS-SE/HealthHeroes/assets/122952241/427f7b99-dd51-4358-826f-804c3ad3cdf8)