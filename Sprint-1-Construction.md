Sprint 1 of the HealthHeroes project encompasses implementing the profile page. This page presents the Construction Model for the sprint.
# Requirements
### Sprint Backlog
|**Label**|**User Story**|
| ------------- | ------------- |
| Create Profile Page | As a _Player_ I want to create a profile page including my username/ screen name, number id, and birthday so that friends can find me. |
| Check My Current Character | As a _Player_ I want to check my current character from the profile page so I can see my progress. |

### Use Case Model
![use_case_model_sprint_1_construction](https://github.com/DUCS-SE/HealthHeroes/assets/123134820/4c49cebe-74de-4874-a160-29aa6b0dc501)


### Actor Details

| **User** | **Description** |
| ------------- | ------------- |
| Player  | A player is a person who uses the app to track their occasional workouts and gain points in game. |

### Abuse Cases

|**Security Risk**|**How**|
| ------------- | ------------- |
|Send a Script via a Reflected Attack| As an _XXS Agent_ I would like to entice a Player to click a link on web page or in a phishing email, which contains a malicious script. The script is reflected off the web server and back to the HealthHeroes Application in an error message.|
|Attack The Web Server| As a Server Attacker I want to exploit a vulnerability in the HealthHeroes mobile app and launch an attack on the HealthHeroes App’s web service.|

# Analysis
## Sequence Diagram for User Stories:
![sprint_1_const_sequence_diagram](https://github.com/DUCS-SE/HealthHeroes/assets/122952241/4b6b6246-7c5c-46f4-b330-142a774db86f)

## Action Diagram for Send a Script via a Reflected Attack:
![action_diagrams](https://github.com/DUCS-SE/HealthHeroes/assets/123134820/a5115afd-d02b-4e29-9c7c-cb16846c1020)

## Action Diagram for Attack The Web Server:
![action_diagram_attack_the_web_server_](https://github.com/DUCS-SE/HealthHeroes/assets/123134820/5b01bcb4-e4cf-471e-a24b-c88d789f8f4d)


# Design
## Class Diagram
![sprint_1_construction_class_design](https://github.com/DUCS-SE/HealthHeroes/assets/122952241/99b4a701-e946-44db-a7e9-81387881fec7)

## Development Model
![sprint_1_const_development](https://github.com/DUCS-SE/HealthHeroes/assets/122952241/29876f7e-989c-489c-b815-d46b9568a10a)

## UI 
![CreateAccountWithText](https://github.com/DUCS-SE/HealthHeroes/assets/64157586/3fe34a8e-ed0e-49f7-baf8-e23cc091a119)

**Note:** Create Account is the startup page for Spring 1. The text input and the submit button will be active.

![CharacterWithText](https://github.com/DUCS-SE/HealthHeroes/assets/64157586/0bf99e04-6073-4f4a-b65b-0bec74d81c2e)

**Note:** The stats are placeholders and the bottom tabs do not navigate.

## Database Model
The data for a profile, character, and the points of interest along the profile will be stored locally on the mobile device in an MySQL database. In later sprints, they will be loaded from a server.

![data design sprint 1 construct](https://github.com/DUCS-SE/HealthHeroes/assets/122952241/f12ccc3f-2799-44e0-858c-15c5cf77bf46)

## Sprint 1 Architecture
![sprint_1_const_arch](https://github.com/DUCS-SE/HealthHeroes/assets/123134820/7039a651-9320-4f9a-9b45-0a8f64fc48b5)


# Implementation
* Documentation:
  * Code Comments:
    * Write comments explaining complex logic, functions, and classes.
    * Place comments above code blocks, not within.
  * Function Documentation:
    * Include a comment block for each function that describes what it does, input parameters, return values, and exceptions.
  * Class Documentation:
    * Have a brief description of each class along with its roles and methods.
* Code Format\
  Consistent code formatting helps with readability and can decrease the amount of merge conflicts. Use these standards:
  * Indentation:
    * Use 4 spaces for indentation
    * Maintain consistent indentation
  * Line Length:
    * Keep lines at a max of 80 characters if possible
    * Break long lines where it makes sense, using appropriate indentation
  * Braces/Brackets:
    * Place opening and closing braces on their own line
  * Spaces:
    * Insert a space after commas, around operators, and between keywords and parentheses
  * Consistent Structure:
    * Organize code into logical sections: imports, constants, class definitions, etc
    * Group related properties/methods together
* Naming Conventions
  * Variables and Methods:
    * Use camelCase for variable and method names
    * Start method names with verbs to indicate their action like ‘getCharacterInfo’
  * Classes:
    * Use PascalCase for class names
    * Avoid abbreviations and use full words where possible
  * Constants:
    * Use UPPER_CASE_WITH_UNDERSCORES for constants
* Secure Coding Principles:
  * Input Validation:
    * Validate all user input to prevent injection attacks
    * Use regular expression or built-in validation to sanitize inputs
  * Parameterization:
    * Use parameterized queries to prevent SQL injection
    * Avoid adding strings together to make queries
  * Authentication and Authorization:
    * Store passwords securely (hashing and salting)
    * Implement role-based access control
  * Session Management:
    * Implement secure session handling
    * Ensure sessions are invalidated after logging out or timing out
  * Error Handling and Logging
    * Make sure that error logs do not leak sensitive information
  * Secure Data Handling:
    * Use encryption for storage and transmission of data
    * Employ secure protocols like HTTPS to communicate between the client and the server

# Testing
## Sprint 1 Acceptance Plan
### Functionality Tested
_Create Profile Page Use Case_

After the completion of Sprint 1 the following functionality of the Create Profile Page Use Case will be implemented:
* The player will make a unique username, screen name, and birthday.
* The player will be able to be identified by username.
* In a later sprint, friends will be implemented: players can find their friends with unique usernames.

### Testing Methodology
An alpha test will be conducted by the developers to verify that each of the functionalities listed are implemented. For purposes of the test username: "aaa", screen name "hero", and birthday "01/01/1999" will be used. Most of the functionalities can be verified by visual inspection. Each element should be displayed with the appropriate title.

## Sprint 1 Unit Testing Guidelines
The tests should be organized logically by their feature or functionality. The names of the tests should be clear and consistent. The majority of the code should be covered, especially the critical paths. They should test both common and edge cases. Use asserts to catch any unexpected outputs. The tests should be isolated from other dependencies like a database or API. The execution time of the tests should be consistent and fast, and each one should be documented with a description of the purpose.

## Sprint 1 Integration Plan
The first thing to be integrated will be the backend and database. The logic in the backend should properly interact with the MySQL database. To test this, we will write code to create a profile in the backend to see if the data is stored correctly in the database. Then, we will attempt to retrieve data from the database to confirm accuracy. Next to be integrated would be the UI. The Create Account page will be implemented with the backend to ensure the user can create a profile. To test this, we will create a profile using the UI and check that everything went as expected. Then, the character page will be implemented to allow the new user to view their character on their profile. This will be tested by going to the character page and seeing if the correct information is shown. Then, all the components will be integrated together to complete the workflow. This is when we'd test the entire workflow by creating an account, and then viewing the character on that account to ensure everything is working properly.

## Sprint 1 Security Test Plan
There will be several tests to ensure coding and security guidelines are followed. Various inputs like special characters and malicious payloads will be tested to ensure validation and sanitization. There will be tests to make sure it is not possible to have unauthorized access using common attacks like brute forcing and password cracking. Privilege escalation using common techniques will be tested to ensure it's not possible. Session handling and expiration will be tested. All sensitive data will be tested for encryption, and error messages will be checked to make sure no sensitive info is being leaked. 
