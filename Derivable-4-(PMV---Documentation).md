# 1. Project Requirements

| **Requirement Identifier** | **Requirement** | **Developed (Yes/No)** |
| ---------------------- | ----------- | ------------------ |
| 1.                     | Users can create a project of projects and include persons | No                   |
| 2.                     | Users can link the project with a calendar |                    | Yes
| 3.                     | Users can implement a percent bar to follow the process of the members of a project | No                   |
| 4.                     | Users can create a task table | Yes                   |
| 5.                     | Users can put a background image for the table |No                    |
| 6.                     | Users can create a limit of delivery time to do a task | Yes                   |
| 7.                     | Users can change the people who are assigned to a task| Yes                   |
| 8.                     | When the task is 100%, the user can move it to status approval, and someone with a higher role needs to verify the task |                    |
| 9.                     | Users can have a view of the stats of work | Yes                   |
| 10.                     | Users can create their account with social media or email (Facebook, Gmail, Outlook) | No                   |
| 11.                     | Users could access the configuration interface, for editing the usage, aspect and accessibility of the different things in TaskHub | Yes                   |
| 12.                     | The users which manage a project could change the role that a participant of it had at first | Yes                   |
| 13.                     | Users can access the projects they are added to or involved in directly from the main dashboard |Yes                    |
| 14.                     | Users could exit from a project | Yes                   |
| 15.                     | Users can consult the TaskHub user manual or the FAQ section for its use | No                    |
| 16.                     | In a future implementation, users would create an account for TaskHub, using an e-mail, phone number, etc | Yes                   |
| 17.                     | In a future implementation, users would access their accounts in TaskHub, in order to save the projects there | Yes                   |
| 18.                     | In a future implementation, users would have access to a chat with the participants of a project, in order to improve the communication | No                    |
# 2. Poster
# 3. System Design
## 3.1. Logic View
## 3.2. Data Model
Here is the data modelation of TaskHub, with the tables that we will implement in the whole project.

[[figs/DataModel.png]]

### 3.2.1. Data Dictionary
Here we will present the Data Dictionary from the Data Model of TaskHub (Just for the tables that we implemented). 

### User
| Name | Type | Description | Restriction |
| ---- | ---- | ----------- | ----------- |

### Project
| Name | Type | Description | Restriction |
| ---- | ---- | ----------- | ----------- |

### Task
| Name | Type | Description | Restriction |
| ---- | ---- | ----------- | ----------- |

### User_From_Projects
| Name | Type | Description | Restriction |
| ---- | ---- | ----------- | ----------- |

## 3.3. Implementation View
Here we will present the component diagram, with the components of Accounts, Tasks, Projects, Main Page and Data Analytics from TaskHub.

[[figs/ComponentDiagram.png]]

## 3.4. Deployment View
Here we will present the deployment diagram asociated with TaskHub.

[[figs/DepDiagram.png]]

# 4. Usability Analysis

| **Comment/Observation** | **Possible Improvement Action** | **Improvement Implementation (Yes/No)** |
| ---------------------- | ----------- | ------------------ |
| The general idea of the product is well implemented, but the protocol of the accesibility has to be more simplfied | Implement a better entry protocol, where when the user registers or logs in, TaskHub's home page directly displays the projects they have for greater accessibility and ease of use | Yes                   |
| The design of the page needs to improve, as it does not feel fresh, and the aesthetics may change | Change the layout of the page to one we consider better, with smoother patterns and more up-to-date | Yes |
| An interface can be added in which, when creating a project or task, a message such as "Project/Task created successfully" appears | Implement said interface with the message | In development |
                  

# 5. Future Work

In a future job and product implementation for TaskHub, we would like our process and how it works to truly stand out from other web applications. 

## 5.1. Pending Requirements & Implementations
First and foremost, we plan to finalize the details that we haven't been able to implement during our time working with TaskHub. We want to conclude this stage by finishing our initial idea and prototypes, paving the way for a new phase.

In summary, we need to implement many of the requirements we had initially planned for our project, such as:

* A user can create a "Project of Projects," in which several projects are contained within a larger one. We believe this could be essential for what TaskHub represents a versatile and innovative tool. Due to organizational and time constraints, we couldn't implement this feature earlier.

* A user can register and log in to TaskHub with an account from a social network (Facebook, Google, Outlook). We didn't implement this aspect as we felt it wasn't very crucial for the delivery of our product as an PMV. However, it would enhance accessibility.

* Each project will have a link that can be shared for other users to join. Due to time constraints, we couldn't develop this idea in TaskHub.

## 5.2. Future Implementations

Now, thinking about a future development in which we can continue working on TaskHub as a product entirely our own, dedicating effort, time, and knowledge, we have considered many aspects that could increase the scalability of the web application. We'll mention some, but creativity and inspiration to think of new things will never be lacking.

* Implement an internal chat so that project members can share, interact, and communicate with each other. This implementation requires various scalability factors for TaskHub's product, including database and design considerations. For a future implementation, it would be excellent for enhancing the user experience.

* Design a mobile application without the need for a browser. This implementation would be on a larger scale, involving many technical aspects requiring development personnel, significant time, permissions, etc.

* Implement a workspace within the TaskHub web application where many assigned tasks can be performed.

* Implement additional data analysis tools, such as pie charts, bar graphs, predictions, etc.

* Further develop the concept of "Roles" in TaskHub to enable comprehensive analysis of tasks within a project. Roles like observers, evaluators, testers, etc., could be implemented.

* Create a user manual so that people of all backgrounds and experiences can use TaskHub seamlessly.

# 6. Video

