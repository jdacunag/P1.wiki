# 1. Introduction
## 1.1. Objectives
### 1.1.1. General objectives
### 1.1.2. Specific Objectives
## 1.2. Main goal
## 1.3. Product overview
### 1.3.1. User view
### 1.3.2. Accessibility
## 1.4. Scope
## 1.5. Definitions
## 1.6. User stories
* Users can create a project of projects and include persons.
* Users can link the project with a calendar.
* Users can implement a percent bar to follow the process of the members of a project.
* Users can create a task table.
* Users can put a background image for the table.
* Users can create a limit of delivery time to do a task.
* Users can add notes to a task.
* Users can delete a task.
* Users can delete someone from the project.
* Users can change the limit time to do a task.
* Users can change the people who are assigned to a task.
* Users can create their account with social media or email (Facebook, Gmail, Outlook).
* When the task is 100%, the user can move it to status approval, and someone with a higher role needs to verify the task.
* Users can have a view of the stats of work.

# 2. Specific Requirements
## 2.1. Interfaces sketch
Will have a side panel with all settings and have in the middle of the screen have kind card layouts with all the projects and in the upper part of the layouts settings of the project.
Inside the project page will see and add to create layouts with the task and  side panel too
but tiny and the background have personalization by preferences of the user.

## 2.2. Functions sketch
The functionality of the main page that the user will have in technical terms, we have planned it as follows (here we’re not going to enunciate all the functionalities of the app):
* When the user gets into the settings, a new page will be displayed which will have all the information and the functionalities of that action, also if the user makes a change of settings it will be saved in the database so that change can be carried out.
* When the user creates a new project, it will display an interface for them to edit the configurations of that project. Additionally, a space will be created in the database, and the software code will enable the website to be functional with this.
* When the user decides to share a link to join a project, we will have an implemented algorithm to create this link and ensure that it is accurate in connecting them to the intended project they want to join. Additionally, the user will enter the creator's project database to become attached to it.

These are just a few of the technical functionalities that the web application we are developing contains. Many more will be added to achieve the planned objective

## 2.3. Tools sketch
For the development and build of our project, TaskHub, we are going to use a programming language easy to understand, well optimized and scalable. Then, we will work with a non-structured database to store the user information and the recordings more dynamically, we are going to use React as framework tool its a plus that we want to add, for the interface and visual we are going to use tools that match and could be used easily with the others, as Django.

* Python
* MongoDB
* React
* Html
* Django
* Css

# 3. References
## 3.1. Definitions References
We take the definitions and the meanings of some concepts from this pages and websites:
* https://aws.amazon.com/es/what-is/web-application/#:~:text=Una%20aplicaci%C3%B3n%20web%20es%20un,proporcionar%20servicios%20de%20forma%20remota.}
* https://asana.com/es/resources/project-administrator
* https://pro.arcgis.com/es/pro-app/latest/help/tasks/whatistask.htm

## 3.2. Modeling planting references
We were investigating different models of interfaces in two kinds of ways. First of all, we search websites which have the organization and design that we are looking for, in addition to the characteristics already mentioned such as simplicity, accessibility, etc. We figured out that websites like “Lucidchart” contain all those characteristics that we are looking for in our project, and we want to implement something similar as a base.

On the other hand, we were investigating some website pages that could be similar to the prototype that we’re planning, but those websites we believe aren't that simple for those normal users that aren’t in the software world. Websites like Trello and Atlassian, are some examples of models that we have in mind as a base of our project, and then we considered them as competition on the market in that matter.
* https://trello.com/ 
* http://www.atlassian.com/
