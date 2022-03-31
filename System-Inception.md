# MOM - System Inception
The System Inception model of the Master Of Menu application. This model provides the initial requirements, technology plan, risk analysis, security assessment and the architecture for the system.


* [Requirements](#initial-requirements)  
    * [Product Users](#product-users)
    * [Backlog](#backlog)
    * [Use Case Diagram](#use-case-diagram)
* [Technology Plan](#technology-plan)
* [Risk Analysis](#risk-analysis)
* [Effort Estimate](#effort-estimate)
* [Initial Architecture](#initial-architecture)

---

## Requirements
### Product Users
| **User** | **Description** | 
| :---     |  :------        |
| Child    | A Child is a person who needs a recipe. |
| MOM      | A MOM is a person who uploads recipes to the app. A MOM can use the app like a Child but a Child can not upload recipes. |


### Backlog
| **Label** | **User Story** |
| :---      |  :------       |
| Login | As a *Child* or *MOM* I want to be able to log in to the application |
| Search for recipe | As a *Child*, I want to view a list of recipes that only use the ingredients I have, so that I can cook without having to go to the store. |
| Make a profile | As a *Child* I want to be able to make a profile on the application.|
| Save a recipe | As a *Child* I want to be able to save recipes that I enjoyed to my profile so that I can find them easily. |
| Rate recipes | As a *Child* I want to be able to rate recipes so other children can know which recipes are liked and disliked. |
| Commenting | As a *Child* I want to be able to comment on recipes, that way I can let others know exactly what I thought about the recipe. |
| App read recipe to child | As a *Child* I want to hear the recipe when I am cooking. |
| Upload recipe | As a *MOM* I want to be able to upload recipes so that the children using the application can have more recipes to choose from. |
| Validate uploaded | As a *MOM* I want all recipes that are uploaded to be validated so that they are not harmful to my children. |



### Use Case Diagram
The following diagram shows the requirements model of the Master Of Menu application. Functional requirements are represented using a green background, non-functional requirements are represented using a purple background and security requirements are represented using a yellow background.  

<img src="images/simple_use_case_diagram.png" width="400" height="">

---

## Technology Plan
| **Technology** | **Experience Rating** |
| :-----          |  :--:                 |
| **Phone App Technologies** | |
| iOS | None |
| Android | None |
| Flutter | None |
| React Native | None |
| **Application & Web Development** | |
| JavaScript | Moderate |
| React.js | Small Scale |
| HTML 5 | Moderate |
| CSS | Moderate |
| Java | Small Scale |
| Iconic Framework | None |
| **Web Server** | |
| PHP | Small Scale |
| Node.js | Small Scale |
| **Database** | |
| MySQL | Small Scale |
| MongoDB | Small Scale |
### Experience Rate Scaling
1. None
2. Tutorial
3. Small Scale
4. Moderate
5. Extensive

---




## Risk Analysis
### Business Goals
| **ID**   | **Business Goal** |
| -----    | ----------------- |
| Bus-Usrs | Teach users that many meals can be cooked with the simple      ingredients they already have.|
| Bus-Val  | Help users save money by using what they already have at home. |
| Bus-Eas  | Create an easy way to find recipes. |
| Bus-Exp  | Help expose users to recipes they wouldn’t have known about otherwise. |  

### Business Risks
| **ID**    | **Business Risk** | **Description** |
| -----     | ----- | ------ |
| Bus-R-1   | The App fails to meet the acceptance criteria. | Failure to meet acceptance criteria will affect the launch date for the app and could affect establishment of the reputation needed to capture the market. |
| Bus-R-2   | The app fails to work on all major platforms. | If the app fails to not work on one of the major platforms, then we will fail to reach that audience. |
| Bus-R-3   | A security weakness in the app causes app and/0r supporting system failure. | This app is about helping people find recipes to help them cook dinner. If they find harmful recipes or even receive viruses from the usage of our app, this could reflect negatively on the business. |
| Bus-R-4   | The use of other recipe sites causes legal issues. | Not all recipes will be coming from our company. We plan on utilizing other sites to help form an archive of recipes for our users to look through. If we do not gather these recipes with the permission of the other sites, this could reflect negatively on the company publicly and legally. |

### Business Risk Ratings
| **ID**    | **Business Risk** | **Likelihood** | **Impact** | **Severity** |
| -----     | -----             |     :-----:    |  :-----:   |    :-----:   |
| Bus-R-1   | The App fails to meet the acceptance criteria. | H | L | L |
| Bus-R-2   | The app fails to work on all major platforms. | H | H | H |
| Bus-R-3   | A security weakness in the app causes app and/0r supporting system failure. | H | M | M |
| Bus-R-4   | The use of other recipe sites causes legal issues. | L | H | L |

### Technical Risks
| **ID**    | **Technical Risk** | **Mitigation** |
| ----      |     ------         |   ------        |
| Tech-R-1  | Limited experience designing an app. | Schedule for and work through online tutorials/classes. |
| Tech-R-2  | Limited experience developing an app. | Schedule for and work through online tutorials/classes. |
| Tech-R-3  | Little experience with tools needed to develop the app. | Schedule for and work through online tutorials and read through documentation on the tools needed to develop the app. | 
| Tech-R-4  | Time for the developer to work on the project is limited due to the demands of their class schedule. | Explicitly use a calendar to plan daily schedules. Allocate specific time periods to work on the project. |

### Technical Risk Severity
| **ID**    | **Technical Risk** | **Bus-Usrs** | **Bus-Val** | **Bus-Eas** | **Bus-Exp** |
| ----      | ------             |     :----:   |   :----:    |   :----:    |   :----:    |
| Tech-R-1  | Limited experience designing an app. | - | H | H | H |
| Tech-R-2  | Limited experience developing an app. | - | H | H | H |
| Tech-R-3  | Little experience with tools needed to develop the app. | - | H | H | H |
| Tech-R-4  | Time for the developer to work on the project is limited due to the demands of their class schedule. | M | - | - | - |

---

## Effort Estimate


---

## Initial Architecture
<img src="images/Initial-Architecture.png" width="550" height="380">