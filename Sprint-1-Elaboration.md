# MOM - Sprint 1 Elaboration
The System Elaboration model of the Master Of Menu application. This model provides the initial requirements, object analysis for the user stories, class diagram, architecture and acceptance plan.

* [Requirements](#initial-requirements)  
    * [Backlog](#backlog)
    * [Use Case Model](#use-case-model)
    * [Actor Details](#actor-details)
* [Requirements Analysis](#requirements-analysis)
    * [Search Recipe Story](#search-recipe-story)
        * [Object Analysis (Search Recipe)](#object-analysis-search-recipe)
    * [Input Ingredients Story](#input-ingredients-story)
        * [Object Analysis (Input Ingredients)](#actor-details)

* [Design](#design)
    * [Elaboration Class Diagram](#elaboration-class-diagram)
    * [Elaboration Architecture](#elaboration-architecture)
* [Sprint 1 Acceptance Plan](#sprint-1-acceptance-plan)
* [Sprint 1 Architecture](#sprint-1-architecture)
    * [Functionality Tested](#functionality-tested)
    * [Testing Methodology](#testing-methodology)

## Requirements

### Sprint Backlog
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

## Requirements Analysis
### Search Recipe Story
*For sprint 1, the search will return every recipe in the database. The functionality to do more advanced searches will be implemented in future sprints.*  
#### Object Analysis (Search Recipe)
<img src="images/ElaborationImages/ObjAnalysisSearchRecipe.png" width="800">


### Input Ingredients Story
*For sprint 1, the ability to input ingredients will be limited to checking boxes for a few ingredients of our choosing. In later sprints the number of ingredients available will increase and the feature to select how much you have of each ingredient will be implemented.*

#### Object Analysis (Input Ingredients)
<img src="images/ElaborationImages/ObjAnalysisInputIngredient.png" width="800">

## Design
### Elaboration Class Diagram
<img src="images/ElaborationImages/ElaborationClassDiagram.png" width="800">

### Elaboration Architechture
<img src="images/ElaborationImages/ElaborationArchitecture.png" width="800">

## Sprint 1 Acceptance Plan

### Functionality Tested
#### Search Recipe Use Case
After the completion of Sprint 1 the following functionality of the Search Recipe Use Case will be implemented:  

* The user can search for a recipe.  
* A set list of recipes will be retrieved from database and displayed to the user.  

#### Input Ingredients Use Case
After the completion of Sprint 1 the following functionality of the Input Ingredients Use Case will be implemented:  
* The user will be able to enter in ingredients.  
* The user will be able to save the ingredient list to a database (ingredients list will not have functionality)  


### Testing Methodology
An alpha test will be conducted by the developers to verify that each of the functionalities listed are implemented. Most of the functionalities can be verified by visual inspection.

