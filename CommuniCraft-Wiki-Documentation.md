Welcome to the CommuniCraft wiki documentation. This comprehensive guide will help you navigate through the features, APIs, and collections of CommuniCraft, an online platform dedicated to fostering collaborative craftsmanship within a vibrant community of craft enthusiasts and artisans.

### ### Introduction

CommuniCraft is an online platform designed to connect craft enthusiasts and artisans, providing them with the tools and resources necessary for collaborative craftsmanship. Users can share ideas, collaborate on projects, learn from each other, and showcase their creative endeavors.

### ##  APIs Overview

CommuniCraft provides a set of APIs to interact with its various collections, enabling users to perform CRUD (Create, Read, Update, Delete) operations on user data, projects, collaborations, tasks, resources, and showcases. Additionally, the platform integrates a weather API to provide users with current weather information.

### Collections

## User Collection
* **Attributes:** Username, Email, Password, Craft Skills, Interests, Contact Information
* **Endpoints** : 
**1. Sign Up ** : 
http://localhost:5000/user/signup
This endpoint allows users to sign up by creating a new account. The HTTP POST request should be sent to http://localhost:5000/user/signup with the required payload in the raw request body.
{
 "Username": "leen123",
 "Email": "leen@gmail.com",
 "Password": "leenFaihaa"
}




