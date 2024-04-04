Welcome to the HealthHeroes wiki!

# **Requirements Model**
## Product Users

| **User** | **Description** |
| ------------- | ------------- |
| Player  | A player is a person who uses the app to track their occasional workouts and gain points in game. |

## Backlog

| **Label** | **User Story** |
| ------------- | ------------- |
| Check Points | As a *Player* I want to check the points I have earned so that I can use them to level up. |
| Random level up | As a *Player* I want to be able to randomly level up so that I can grow my character. |
| Custom level up | As a *Player* I want to be able to level up in a way that is customizable so that I can grow my character in a way of my choice. *Subcase of Read About Possible Character Modifications* |
| Earn Points | As a *Player* I want to earn points so that I am able to use them on my character. These points can be earned through tracking multiple forms of exercising such as biking and running. |
| Create Profile Page | As a *Player* I want to create a profile page including my username/ screen name, number id, and birthday so that friends can find me. |
| Check Friends leaderboard | As a *Player* I want to check my Friends leaderboard so that I can compete with friends. |
| Check My Current Character | As a *Player* I want to check my current character so I can see my progress. |
| Interact Easily | As a *Player* I want to be able to interact easily so that I can focus on working out and not have to think about the app. |
| Track My Run | As a *Player* I want to be able to see how far I have gone on a run so that I can see how much time I have worked out, the map of my run, and how many calories I have burnt. *Subcase of Earn Points* |
| Track My Bike | As a *Player* I want to be able to see how far I have gone on a bike so that I can see how much time I have worked out, the map of my bike, and how many calories I have burnt. *Subcase of Earn Points* |
| Read About Possible Character Modifications | As a *Player* I want to be able to read about possible character modifications so that I can know what I am gaining points to achieve and know how many points the modifications would cost. *Subcase of Check My Current Character*|
| Watch Game Tutorial | As a *Player* I want to be able to watch a tutorial of the app so that I know all of the features and what I can do with the app. |
| Read Interface | As a *Player* I want to be able to read the app interface so that I can properly use the features. |
| Accurate GPS Position | As a *Player* I would like my position to be read by the app correctly within 0.1 miles so that I can track my distance traveled and be certain that the data is fairly accurate. |
| View character attributes in detail | As a *Player* I want to be able to view my character attributes so that I know what I have changed about my character from the generic selection character. *Subcase of Check My Current Character* |
| Encrypt Data Exchange | As a *Player* I would like the user data I enter to be encrypted when I level up/ interact with my character or track a workout so that I can be certain that the integrity of my user data is maintained. |



## Use Case Diagram
The following diagram provides a graphical depiction of the HealthHeroes App requirement model. Functional requirements are represented using a blue background, non-functional requirements are represented using a purple background, and security requirements are represented using a golden background.
![Use case diagram ](https://github.com/DUCS-SE/HealthHeroes/assets/123134820/406aeb10-1730-4a43-b658-1ccf4dcd0a4f)


## Technology Plan
|**Technology**|**Experience Rating**|
| ------------- | ------------- |
|**Phone App Technologies**||
|iOS|Tutorial|
|Android|Tutorial|
|React Native|Tutorial|
|Flutter|None|
|**Health App Integration**||
|Samsung Privileged Health|None|
|HealthKit(Apple)|None|
|**Application & Web Development**||
|Javascript|Moderate|
|Typescript|Small Scale|
|Java|None|
|JQuery Mobile|None|
|Bootstrap Framework|None|
|**Web Server Scripting**||
|Node.js|Moderate|
|PHP|Tutorial|

### Experience Rating Scale
|**Rating Value**|**Description**|
|----------------|---------------|
|None|No experience using the technology|
|Tutorial|Have worked through tutorials on the technology or have used the technology in a class|
|Small Scale|Have completed a project for a class using the technology or completed a small program on your own to learn the technology|
|Moderate|Have used the technology in more that one class or have used in some job|
|Extensive|Have used the technology extensively on a job|

## Risk Analysis
The Risk analysis that follows is based upon the analysis on the following page, [Risk Analysis Worksheet](https://github.com/DUCS-SE/HealthHeroes/wiki/Risk-Analysis-Worksheet)

**HealthHeroes Technical Risk Severity**
|||**Business Goals**|**Business Goals**|**Business Goals**|
| ------------- | ------------- |:-------------:|:-------------:|:-------------:|
|**ID**|**Technical Risk**|**Bus-Mkt**|**Bus-Hth**|**Bus-Engm**|
|Tech-R-1|Little experience developing apps for mobile devices.|-|M|H|
|Tech-R-2|Little experience integrating with other systems.|-|L|H|
|Tech-R-3|Time to develop the app will be limited due to student scheduling.|M|-|-|
|Tech-R-4|Integration with too few fitness devices and apps.|H|-|H|
|Tech-R-5|Incompatible with older devices.|H|-|H|
|Tech-R-6|No experience developing multiplayer systems.|-|-|H|
|Tech-R-7|Gamification has low effectiveness.|M|H|H|

**HealthHeroes App Risk Mitigation Plan**
|**ID**|**Risk**|**Mitigation**|
| ------------- | ------------- |------------- |
|Tech-R-1|Little experience developing apps for mobile devices.|Work through online tutorials to learn.|
|Tech-R-2|Little experience integrating with other systems.|Work through online tutorials to learn.|
|Tech-R-3|Time to develop the app will be limited due to student scheduling.|Communicate with members to make a calendar to schedule time for them to work.|
|Tech-R-4|Integration with too few fitness devices and apps.|Add compatibility to as many devices and apps as possible (possible partnerships).|
|Tech-R-5|Incompatible with older devices.|Test the app on many devices, and add support for as many mobile devices as possible.|
|Tech-R-6|No experience developing multiplayer systems.|Work through online tutorials to learn.|
|Tech-R-7|Gamification has low effectiveness.|Collect player data and conduct surveys to regularly adjust gamification elements.|

## Effort Estimate
### Nominal Effort Calculation
|**Screen/Report**|**Complexity**|**Obj Points**|**Notes**|
| ------------- | ------------- |------------- | ------------- |
|Game|Medium|2|Screen will be where the user plays the game|
|Health Tracking|Medium|2|Screen will display several bits of data related to health|
|**Subscreens**||||
|View Points|Simple|1|Text displaying your total current points|
|View Character|Simple|1|Displays your character that you are playing with|
|View Character Modifications|Simple|1|Images displaying possible character modifications and how much it costs|
|View Character Attributes|Simple|1|Text displaying all of the current attributes for your character|
|View Tutorial|Simple|1|A simple video tutorial on how to play|
|Level Character Up|Medium|2|Page where you can spend points to level up your character|
|*||7|Object points for game screen|
|Create Profile|Medium|2|Create a user profile|
|Check Leaderboard|Simple|1|List of players ranked accordingly|
|Track Workout Progress|Simple|1|Text displaying the progress of your workout|
|_Screen Total_||15|Total object points for the screens|
|**3GL Components**||||
|Health App Integration|2@10|20|Support to connect app to several different health apps|
|Game Components|2@10|20|Backend of the game and how everything works|
|Server Components|2@10|20|Scripts for managing interaction with the app|
|_3GL Total_||60|Total object points for the 3GL modules|
|**Total Object Points**||75|Total object points for the project|

### Effort Estimate
Assumptions
* Productivity (PROD)
  * PROD estimate is nominal (11)
  * Justification: experience with some technologies in the technology plan
* No code reuse is anticipated so Adjusted Effort = Nominal Effort(NOP) = 75 object points
* Effort Estimate in person months (PM)
  * Effort(PM) = 75/11 = 6.82 person months
* Effort in Calendar Schedule
  * Author @ 12 hours per week
  * Assistant @ 18 hours per week
  * 120 hours (30x4) per month on the project
  * 7.96 months - (140 hours/person month x 6.82 person month)/ 120 hours/month

### Initial Architecture
!!!!put graph here!!!!!

## Abuse Cases

|**Security Risk**|**How**|
| ------------- | ------------- |
|Send a Script via a Reflected Attack| An XXS Agent entices a user of the application to click a link on web page or in a phishing email, which contains a malicious script. The script is reflected off the web server and back to the HealthHeroes Application in an error message.|
|Attack The Web Server| A Server Attacker exploits a vulnerability in the mobile platform and launches an attack on the HealthHeroes App’s web service.|

