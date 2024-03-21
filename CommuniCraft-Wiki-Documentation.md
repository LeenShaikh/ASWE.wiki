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




