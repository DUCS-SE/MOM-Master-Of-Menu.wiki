# MOM - Sprint 1
Sprint 1 will focus on the basic functionality of the MOM application. The user stories chosen for sprint 1 are the Input Ingredients story and the Search Recipe story. Thhe implementation of these strories will show both the User Interface of as well as the core functionality of our application.

* [Requirements](#initial-requirements)  
    * [Backlog](#backlog)
    * [Use Case Model](#use-case-model)
    * [Actor Details](#actor-details)
    * [Abuse Cases](#abuse-cases)
* [Technology Plan](#technology-plan)
* [Risk Analysis](#risk-analysis)
* [Sprint 1 Architecture](#sprint1-architecture)

## Requirements
### Backlog
| **Label** | **User Story** |
| :---      |  :------       |
| Search Recipe | As a Child I want to be able to search for recipes so that I can find new recipes. |
| Input Ingredients | As a Child I want to be able to input the ingredients I have at home, so that I can recieve recipes that use only what I have.  |


### Use Case Model
<img src="images/Sprint1_Use_Case_Diagram.jpeg" width="400">


### Actor Details
| **Actor** | **Description** |
| :---      |  :------       |
| Child | A child is a user who needs a recipe. |

### Abuse Cases
| **Label** | **Abuse Case Story** |
| :---      |  :------       |
| SQL Injection | As a database hacker, I want to input valid SQL into the search field to exfiltrate sensitive data from the MOM database. |
| Injection | As a maliscious user, I want to input code that will be executed by the MOM app in order to compromise data or gain control of remote systems. |
| XSS | As a malicious scripter, I want to exploit a cross site scripting vulnerability to compromise a user's machine. |

## Technology Plan
| **Technology** | **Experience Rating** |
| :-----          |  :--:                 |
| **Device** | |
| Android | Small Scale |
| **App Development** | |
| Flutter (uses Dart lang) | None|
| **Database** | |
| MySQL | Small Scale |
| **Web Server** | |
| Node.js | Small Scale |



## Risk Analysis
| **ID** | **Technical Risk** | **Mitigation** |
| ---- | ---- | ----  |
| Tech-R-1 | Limited experience designing an app. | Schedule for and work through online tutorials/classes. |
| Tech-R-2 | Limited experience developing an app. | Schedule for and work through online tutorials/classes. |
| Tech-R-3 | Little experience with tools needed to develop the app. | Schedule for and work through online tutorials/classes and read through the documentation on the tools needed to develop the app. |
| Tech-R-4 | Time for the developers to work on the project is limited due to the demands of their class schedule. | Explicitly use a calendar to plan daily schedules. Allocate specific time periods to work on the project. |


## Sprint 1 Architecture
<img src="images/Initial-Architecture.png" width="400">