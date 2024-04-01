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
| Custom level up | As a *Player* I want to be able to level up in a way that is customizable so that I can grow my character in a way of my choice. |
| Earn Points | As a *Player* I want to earn points so that I am able to use them on my character. |
| Create profile page | As a *Player* I want to create a profile page including my username/ screen name, number id, and birthday so that friends can find me. |
| Check Friends leaderboard | As a *Player* I want to check my Friends leaderboard so that I can compete with friends. |
| Check my current character | As a *Player* I want to check my current character so I can see my progress. |
| Interact Easily | As a *Player* I want to be able to interact easily so that I can focus on working out and not have to think about the app. |
| Track my run | As a *Player* I want to be able to see how far I have gone on a run so that I can see how much time I have worked out, the map of my run, and how many calories I have burnt. |
| Track my bike | As a *Player* I want to be able to see how far I have gone on a bike so that I can see how much time I have worked out, the map of my bike, and how many calories I have burnt. |
| Read About Possible Character Modifications | As a *Player* I want to be able to read about possible character modifications so that I can know what I am gaining points to achieve and know how many points the modifications would cost. |
| Watch Game Tutorial | As a *Player* I want to be able to watch a tutorial of the app so that I know all of the features and what I can do with the app. |
| Read Interface | As a *Player* I want to be able to read the app interface so that I can properly use the features. |
| Accurate GPS Position | As a *Player* I would like my position to be read by the app correctly within 0.1 miles so that I can track my distance traveled and be certain that the data is fairly accurate. |
| View character attributes in detail | As a *Player* I want to be able to view my character attributes so that I know what I have changed about my character from the generic selection character. |

## Revised:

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



## Use Case Diagram
![Use case diagram ](https://github.com/DUCS-SE/HealthHeroes/assets/123134820/406aeb10-1730-4a43-b658-1ccf4dcd0a4f)


## Risk Analysis
**HealthHeroes Business Goals**
|**ID**|**Business Goal**|**Description**|
| ------------- | ------------- |------------- |
|Bus-Mkt|Take advantage of an untapped market.|We need to develop a unique experience that no other app has done.|
|Bus-Hth|Have a positive impact on the user’s health in a fun way.|The goal is to create an app that will encourage people to have healthier lifestyles while still having fun.|
|Bus-Engmt|Increase user engagement of the app.|Increase engagement by creating something that users will want to come back to and interact with frequently.|

**HealthHeroes App Business Risks**
|**ID**|**Business Risk**|**Description**|
| ------------- | ------------- |------------- |
|Bus-R-1|The app encourages someone to over-exert themselves leading to bad health.|Causing a health problem due to addiction to the app/improper health guidance would negatively effect the reputation of the app and company.|
|Bus-R-2|Changes to another system interrupts the operation of the app.|The app depends on the usage of already existing health apps that track your health. If the integration with these changes or one goes out of service, it could negatively impact the userbase of the app.|
|Bus-R-3|The app fails to work consistently across all platforms.|Different phones and health apps may have different ways of tracking health. If there is a certain device that gives a user an advantage, other users could see this as unfair and lose motivation.|
|Bus-R-4|Security weaknesses lead to private information being leaked.|Since the app will be integrated with health apps, it will be dealing with personal health information. If there is a flaw in security, this could lead to user health information being leaked along with usernames and passwords. This would significantly effect the reputation of the app and company.|

**Ratings for HealthHeroes App Business Risks**
|**ID**|**Business Risk**|**Likelihood**|**Impact**|**Severity**|
| ------------- | ------------- |:-------------: |:-------------: |:-------------:|
|Bus-R-1|The app encourages someone to over-exert themselves leading to bad health.|VH|M|M|
|Bus-R-2|Changes to another system interrupts the operation of the app.|L|H|L|
|Bus-R-3|The app fails to work consistently across all platforms.|H|H|H|
|Bus-R-4|Security weaknesses lead to private information being leaked.|L|VH|M|
|Legend|
|Very High|VH|
|High|H|
|Moderate|M|
|Low|L|
|Very Low|VL|

**HealthHeroes App Technical Risks**
|**ID**|**Technical Risk**|**Likelihood**|
| ------------- | ------------- |:-------------: |
|Tech-R-1|Little experience developing apps for mobile devices.|VH|
|Tech-R-2|Little experience integrating with other systems.|H|
|Tech-R-3|Time to develop the app will be limited due to student scheduling.|VH|
|Tech-R-4|Integration with too few fitness devices and apps.|H|
|Tech-R-5|Incompatible with older devices.|H|
|Tech-R-6|No experience developing multiplayer systems.|VH|
|Tech-R-7|Gamification has low effectiveness.|M|

**Relationship of Technical Risks and Business Goals**
|**Business Goal**|**Business Risk**|**ID**|**Technical Risk**|
| ------------- | ------------- |------------- |------------- |
|Take advantage of an untapped market.|Security weaknesses lead to private information being leaked.|Tech-R-1|Little experience developing apps for mobile devices.|
|Take advantage of an untapped market.|Security weaknesses lead to private information being leaked.|Tech-R-2|Little experience integrating with other systems.|
|Take advantage of an untapped market.|Security weaknesses lead to private information being leaked.|Tech-R-3|Time to develop the app will be limited due to student scheduling.|
|Have a positive impact on the user’s health in a fun way.|The app encourages someone to over-exert themselves leading to bad health.|Tech-R-1|Little experience developing apps for mobile devices|
|Have a positive impact on the user’s health in a fun way.|The app encourages someone to over-exert themselves leading to bad health.|Tech-R-3|Time to develop the app will be limited due to student scheduling.|
|Have a positive impact on the user’s health in a fun way.|The app encourages someone to over-exert themselves leading to bad health.|Tech-R-6|No experience developing multiplayer systems.|
|Increase user engagement of the app.|Changes to another system interrupts the operation of the app.|Tech-R-1|Little experience developing apps for mobile devices.|
|||Tech-R-2|Little experience integrating with other systems.|
|||Tech-R-3|Time to develop the app will be limited due to student scheduling.|
||The app fails to work consistently across all platforms.|Tech-R-1|Little experience developing apps for mobile devices.|
|||Tech-R-3|Time to develop the app will be limited due to student scheduling.|
|||Tech-R-4|Integration with too few fitness devices and apps.|
|||Tech-R-6|No experience developing multiplayer systems.|
|||Tech-R-7|Gamification has low effectiveness.|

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

## Abuse Cases

|**Security Risk**|**How**|
| ------------- | ------------- |
|Insecure Design| We would likely have insecure design as we do not know what level of security design is required. As new programmers and product makers we do not have much experience in this field.|
|Software and Data Integrity Failures| Our data integrity would likely not be high as our application deals directly with the health app provided by the phone.|

