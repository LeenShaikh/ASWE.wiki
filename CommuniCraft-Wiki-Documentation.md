Welcome to the CommuniCraft wiki documentation. This comprehensive guide will help you navigate through the features, APIs, and collections of CommuniCraft, an online platform dedicated to fostering collaborative craftsmanship within a vibrant community of craft enthusiasts and artisans.

### ### Introduction

CommuniCraft is an online platform designed to connect craft enthusiasts and artisans, providing them with the tools and resources necessary for collaborative craftsmanship. Users can share ideas, collaborate on projects, learn from each other, and showcase their creative endeavors.

### ##  APIs Overview

CommuniCraft provides a set of APIs to interact with its various collections, enabling users to perform CRUD (Create, Read, Update, Delete) operations on user data, projects, collaborations, tasks, resources, and showcases. Additionally, the platform integrates a weather API to provide users with current weather information.

### ### Collections

## User Collection
* **Attributes:** Username, Email, Password, Craft Skills, Interests, Contact Information
* **Endpoints** : 
**1. Sign Up**
This endpoint enables users to create a new account by signing up. A POST request should be sent to the specified URL with the required payload in the raw request body.

**URL:** `http://localhost:5000/user/signup`

**Request Method:** POST

**Request Body:**
`{`
 `"Username": "leen123",`
 `"Email": "leen@gmail.com",`
 `"Password": "leenFaihaa"`
`}`

**Response:** 
Upon successful account creation, the response will have a status code of 201 so the following message appear:
`"User inserted successfully"`
If the sign-up fails due to an existing email, the response will have a status code indicating the error so the message will be:
`"Email is already exist"`

**2. Login**
This endpoint facilitates user authentication, allowing users to log in to their accounts. It requires a POST request to be sent to the specified URL, providing the necessary credentials in the raw request body.

**URL:** `http://localhost:5000/user/login`

**Request Method:** POST

**Request Body:**
`{`
 `"Email": "ayman11@gmail.com",`
 `"Password": "ayman222"`
`}`

**Response:**
Upon successful login status code 201 ,a token for user authentication. The success message will be included in the response.
If the login attempt fails due to incorrect email or password, the error message will indicate whether the email or password is incorrect.

**4. Show All Users**
This endpoint retrieves a list of all users registered in the system.

**URL:** `http://localhost:5000/user/users`

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about all users.

**5. Show User by ID**
This endpoint retrieves information about a specific user based on their unique identifier.
**URL:** `http://localhost:5000/user/{user_id}` Replace `{user_id}` with the unique identifier of the user.

**Request Method: **GET

**Response:**
The response will contain a JSON object with details about the specified user.

**6. Users with the Same Interest**
This endpoint retrieves a list of users who share a common interest.

**URL:** `http://localhost:5000/user/interest/{interest}` Replace `{interest} `with the specific interest to search for, e.g., DIY projects.

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about users who have the specified interest.

**7. Get All Users Sharing the Same Skill**
This endpoint retrieves a list of users who possess a particular skill.

**URL:** `http://localhost:5000/user/skill/{skill}` Replace `{skill}` with the specific skill to search for, e.g., Woodworking.

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about users who have the specified skill.

**8. Update user**
This endpoint retrieves a list of users who possess a particular skill.

**URL:** `http://localhost:5000/user/update/{user_id}` Replace `{user_id}` with the unique identifier of the user.

**Request Method:** PUT

**Request Body**: 
`{`
 `"Username": "leen99"`
`}`

**Response:**
The response will be a msg shows that the user updated successfully.

## Project Collection
* **Attributes**:Name, Description, Skill Level, Materials Required, Group Size, Category.
* **Endpoints** :

**1. Show All Projects**
This endpoint retrieves a list of all projects available in the system.

**URL:** `http://localhost:5000/project/projects`

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about all projects.

**2. Show Specific Project by ID**
This endpoint retrieves information about a specific project based on its unique identifier.

**URL:** `http://localhost:5000/project/{project_id}` Replace `{project_id}` with the unique identifier of the project.

**Request Method:** GET

**Response:**
The response will contain a JSON object with details about the specified project.

**3. Show Projects in the Same Category**
This endpoint retrieves a list of projects that belong to the same category.

**URL**: `http://localhost:5000/project/category/{category}` Replace `{category} `with the specific category to search for.

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about projects in the specified category.

**4. Update Project**
This endpoint allows for updating the details of a specific project.

**URL:** `http://localhost:5000/project/update/{project_id}` Replace `{project_id}` with the unique identifier of the project to be updated.

**Request Method:**PUT

**Request Body:**
Include the updated details of the project in the request body.
`{`
 `"Group_Size": 5`
`}`

**Response:**
Upon successful update, the response will indicate the project updated successfully.

**5. Add Project**
This endpoint enables users to add a new project to the system.

**URL:** `http://localhost:5000/project/add`

**Request Method:** POST

**Request Body:**
`{`
  `"Name": "Crochet Blanket",`
  `"Description": "Create a cozy crochet blanket using basic crochet stitches.",`
  `"Skill_Level": "Intermediate",`
  `"Materials_Required": ["Yarn", "Crochet Hook"],`
  `"Group_Size": 1,`
  `"Category": "Crochet"`
`}`

**Response:**
Upon successful addition, the response will indicate that the project added successfully.

**6. Delete Project**
This endpoint allows for the deletion of a specific project from the system.

**URL:** `http://localhost:5000/project/{project_id}` Replace `{project_id}` with the unique identifier of the project to be deleted.

**Request Method:** DELETE

**Response:**
Upon successful deletion, the response will indicate that the project deleted successfully.

## Resource Collection
**Attributes**: Name, Quantity, Owner, Location.
**Endpoints:**

**1. Show All Resources**
This endpoint retrieves a list of all resources available in the system.

**URL:** http://localhost:5000/resources

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about all resources.

**2. Show Specific Resource by ID**
This endpoint retrieves information about a specific resource based on its unique identifier.

**URL:** `http://localhost:5000/resources/{resource_id}` Replace `{resource_id}` with the unique identifier of the resource.

**Request Method:** GET

**Response:**
The response will contain a JSON object with details about the specified resource.

**3. Show Resources by Location**
This endpoint retrieves a list of resources located in the specified location.

**URL: **`http://localhost:5000/resources/location/{location}` Replace `{location}` with the specific location to search for.

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about resources in the specified location.

**4. Show Resources by Name**
This endpoint retrieves a list of resources with the specified name.

**URL:** `http://localhost:5000/resources/name/{name}` Replace `{name}` with the specific name of the resource to search for.

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about resources with the specified name.

**5. Update Resource**
This endpoint allows for updating the details of a specific resource.

**URL:** `http://localhost:5000/resources/{resource_id}` Replace `{resource_id}` with the unique identifier of the resource to be updated.

**Request Method:** PUT

**Request Body:**
Include the updated details of the resource in the request body.
`{`
  `"Quantity": 100`
`}`

**Response:**
Upon successful update, the response will indicate that the resource updated successfully.

**6. Add Resource**
This endpoint enables users to add a new resource to the system.

**URL:** `http://localhost:5000/resources`

**Request Method:** POST

**Request Body:**
`{`
  `"Name": "Wood",`
  `"Quantity": 50,`
  `"Owner": "65e2fd0ba5e192102c1ab237",`
  `"Location": "Craft Room"`
`}`

**Response:**
Upon successful addition, the response will indicate that the resource added successfully.

**7. Delete Resource**
This endpoint allows for the deletion of a specific resource from the system.

**URL:** `http://localhost:5000/resources/{resource_id}` Replace `{resource_id}` with the unique identifier of the resource to be deleted.

**Request Method:** DELETE

**Response:**
Upon successful deletion, the response will indicate that the resource deleted successfully.


## ShowCase Collection
**Attributes**:Project ID, User ID, Images, Description, Date Created.
**Endpoints**:

**1. Show All ShowCases**
This endpoint retrieves a list of all showcases available in the system.

**URL:** `http://localhost:5000/showCase/showCases`

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about all showcases.

**2. Show Specific ShowCase by ID**
This endpoint retrieves information about a specific showcase based on its unique identifier.

**URL:** `http://localhost:5000/showCase/{showcase_id}` Replace `{showcase_id}` with the unique identifier of the showcase.

**Request Method:** GET

**Response:**
The response will contain a JSON object with details about the specified showcase.

**3. Show ShowCases for Specific User**
This endpoint retrieves a list of showcases created by a specific user.

**URL:** `http://localhost:5000/showCase/user/{user_id}` Replace {user_id} with the unique identifier of the user.

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about showcases created by the specified user.

**4. Update Showcase**
This endpoint allows for updating the details of a specific showcase.

**URL:** `http://localhost:5000/showCase/update/{showcase_id}` Replace `{showcase_id}` with the unique identifier of the showcase to be updated.

**Request Method:** PUT

**Request Body:**
Include the updated details of the showcase in the request body.

**Response:**
Upon successful update, the response will indicate the success status.

**5. Add Showcase**
This endpoint enables users to add a new showcase to the system.

**URL:** `http://localhost:5000/showCase/add`

**Request Method:** POST

**Request Body:**
`{`
  `"projId": "65f4c1a28d9c5d90d3dc4bc6",`
  `"userId": "65e2f6d8a5e192102c1ab220",`
  `"Description": "ddjjdpqjdweij",`
  `"Images": ""`
`}`

**Response:**
Upon successful addition, the response will indicate that the showcase added successfully.

**6. Delete Showcase**
This endpoint allows for the deletion of a specific showcase from the system.

**URL:** `http://localhost:5000/showCase/{showcase_id}` Replace `{showcase_id}` with the unique identifier of the showcase to be deleted.

**Request Method:** DELETE

**Response:**
Upon successful deletion, the response will indicate that showcase deleted successfully.

## Task Collection
**Attributes**: Collaboration ID, User ID, Description, Deadline, Status.
**Endpoints**

**1. Show Specific Task**
This endpoint retrieves information about a specific task based on its unique identifier.

**URL:** `http://localhost:5000/tasks/{task_id}` Replace `{task_id}` with the unique identifier of the task.

**Request Method:** GET

**Response:**
The response will contain a JSON object with details about the specified task.

**2. Show All Tasks**
This endpoint retrieves a list of all tasks available in the system.

**URL:** http://localhost:5000/tasks

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about all tasks.

**3. Show All Tasks in the Same Collaboration**
This endpoint retrieves a list of tasks that belong to the same collaboration.

**URL:** `http://localhost:5000/tasks/by-collaboration/{collaboration_id}` Replace **{collaboration_id}** with the specific collaboration ID to search for.

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about tasks in the specified collaboration.

**4. Show Task Status**
This endpoint retrieves the status of a specific task.

**URL:** `http://localhost:5000/tasks/status/{task_id}` Replace `{task_id}` with the unique identifier of the task.

**Request Method:** GET

**Response:**
The response will contain the status of the specified task.

**5. Add Task**
This endpoint enables users to add a new task to the system.

**URL:** `http://localhost:5000/tasks/add`

**Request Method:** POST

**Request Body:**
`{`
  `"Collaboration_ID": "65e2f830a5e192102c1ab226",`
  `"User_ID": "65e2fd0ba5e192102c1ab237",`
  `"Description": "Assemble wooden parts into table frame",`
  `"Deadline": "2024-03-09",`
  `"Status": "complete"`
`}`

**Response:**
Upon successful addition, the response will indicate the success status.

**6. Delete Task**
This endpoint allows for the deletion of a specific task from the system.

**URL:** `http://localhost:5000/tasks/{task_id}` Replace `{task_id}` with the unique identifier of the task to be deleted.

**Request Method:** DELETE

**Response:**
Upon successful deletion, the response will indicate the success status.

**7. Update Task**
This endpoint allows for updating the details of a specific task.

**URL:** `http://localhost:5000/tasks/update/{task_id}` Replace `{task_id}` with the unique identifier of the task to be updated.

**Request Method:** PUT

**Request Body:**
Include the updated details of the task in the request body.

**Response:**
Upon successful update, the response will indicate the success status.

## Collaboration Collection
**Attributes:** Project ID, Status.
**Endpoints:**

**1. Show All Collaborations**
This endpoint retrieves a list of all collaborations available in the system.

**URL:** `http://localhost:5000/collaborations`

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about all collaborations.

**2. Show Specific Collaboration**
This endpoint retrieves information about a specific collaboration based on its unique identifier.

**URL:** `http://localhost:5000/collaborations/{collaboration_id}` Replace `{collaboration_id}` with the unique identifier of the collaboration.

**Request Method:** GET

**Response:**
The response will contain a JSON object with details about the specified collaboration.

**3. Show Collaborations by Status**
This endpoint retrieves a list of collaborations with the specified status.

**URL:** `http://localhost:5000/collaborations/status/{status}` Replace `{status}` with the specific status to search for.

**Request Method:** GET

**Response:**
The response will contain a JSON array with information about collaborations with the specified status.

**4. Check if the Collaboration is Complete**
This endpoint checks if the collaboration with the specified ID is complete.

**URL:** `http://localhost:5000/collaborations/checkComplete/{collaboration_id}` Replace `{collaboration_id}` with the unique identifier of the collaboration.

**Request Method:** GET

**Response:**
The response will indicate whether the collaboration is complete or not.

**5. Update Collaboration**
This endpoint allows for updating the details of a specific collaboration.

**URL:** `http://localhost:5000/collaborations/{collaboration_id}` Replace `{collaboration_id}` with the unique identifier of the collaboration to be updated.

**Request Method:** PUT

**Request Body:**
Include the updated details of the collaboration in the request body.

**Response:**
Upon successful update, the response will indicate the success status.

**6. Add Collaboration**
This endpoint enables users to add a new collaboration to the system.

**URL:** `http://localhost:5000/collaborations`

**Request Method:** POST

**Request Body:**
`{`
  `"Project_ID": "65e2f796a5e192102c1ab223",`
  `"Status": "Ongoing"`
`}`

**Response:**
Upon successful addition, the response will indicate the success status.

**7. Delete Collaboration**
This endpoint allows for the deletion of a specific collaboration from the system.

**URL:** `http://localhost:5000/collaborations/{collaboration_id}` Replace `{collaboration_id}` with the unique identifier of the collaboration to be deleted.

**Request Method:** DELETE

**Response:**
Upon successful deletion, the response will indicate the success status.

### ### External API: Weather
**Description:**
This endpoint allows users to retrieve current weather information.
**Endpoint:**

**1.Get Current Weather**

**URL:** `http://localhost:5000/weather/current`

**Request Method:** GET

**Response:**
The response will contain current weather information, including temperature, humidity, wind speed, etc.

### ### Technologies Used and Motivation:

**## Node.js:** Chosen for its lightweight and efficient runtime environment, ideal for building scalable network applications.

**## Express.js:** Selected as the web application framework for Node.js due to its simplicity and flexibility in building RESTful APIs.

**## MongoDB:** Utilized as the NoSQL database for storing application data, providing flexibility and scalability for handling large volumes of craft projects, user profiles, and collaboration data.

**## Postman:** Used as the API development tool for testing and documenting API endpoints, ensuring the reliability and functionality of the CommuniCraft API.

**## Git:** Employed as the version control system for collaborative development, allowing for efficient code management and collaboration among team members.
