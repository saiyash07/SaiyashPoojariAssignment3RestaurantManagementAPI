Restaurant Management API

A RESTful backend API for managing a restaurant system, built with Node.js, Express.js, and MongoDB.

This project provides APIs for user authentication, restaurant management, and menu management. It follows a modular backend structure using routes and database models and is designed to be deployed as a cloud-based web service.

⸻
 Project Overview

The Restaurant Management API is a backend application that provides a structured way to manage restaurant-related data through REST APIs.

The application allows clients such as web applications, mobile applications, or API testing tools like Postman to communicate with the backend using HTTP requests and JSON.

The backend is responsible for:

* User registration and authentication
* Restaurant management
* Menu management
* MongoDB database connectivity
* JSON request and response handling
* RESTful API routing
* Environment-based configuration
* Cloud deployment using Render

⸻
 Features
 Authentication

The API provides user authentication functionality including:

* User registration
* User login
* Password hashing using bcryptjs
* Token-based authentication using jsonwebtoken

 Restaurant Management

The restaurant module is responsible for managing restaurant-related information through dedicated API routes.

 Menu Management

The menu module provides endpoints for managing menu-related information associated with restaurants.
 MongoDB Integration

The application uses MongoDB as its database and Mongoose as the Object Data Modeling (ODM) library.

Database connection is handled through a dedicated configuration file and the MongoDB connection string is loaded securely using an environment variable.
 
 REST API

The backend follows REST-style architecture and communicates using:

* HTTP methods
* JSON request bodies
* JSON responses
* HTTP status codes

 Cloud Deployment

The API is configured for deployment on Render, allowing the backend to be accessed through a public URL instead of only running on localhost.

⸻
 Technology Stack

Technology	Purpose
Node.js	JavaScript runtime
Express.js	Backend web framework
MongoDB	Database
Mongoose	MongoDB ODM
bcryptjs	Password hashing
JSON Web Token	Authentication
dotenv	Environment variable management
Postman	API testing
Render	Cloud deployment
Git & GitHub	Version control

⸻

 Project Structure

Assignment 3/
│
├── config/
│   └── db.js
│
├── middleware/
│   └── ...
│
├── models/
│   └── ...
│
├── routes/
│   ├── auth.js
│   ├── restaurant.js
│   └── menu.js
│
├── controllers/
│   └── ...
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
└── server.js

Important Files

server.js

The main entry point of the application.

It:

1. Loads environment variables
2. Creates the Express application
3. Enables JSON request handling
4. Connects to MongoDB
5. Defines the API welcome route
6. Mounts authentication, restaurant, and menu routes
7. Starts the server

The application uses the following route structure:

/                     → API welcome message
/                     → Authentication routes
/restaurants          → Restaurant routes
/menu                 → Menu routes

⸻

 Installation & Setup

1. Clone the repository

git clone https://github.com/saiyash07/SaiyashPoojariAssignment3RestaurantManagementAPI.git

Move into the project directory:

cd SaiyashPoojariAssignment3RestaurantManagementAPI

⸻

2. Install dependencies

npm install

This installs all required production and development dependencies from package.json.

⸻

3. Configure environment variables

Create a .env file in the root directory:

MONGO_URI=your_mongodb_connection_string
PORT=5000
JWT_SECRET=your_jwt_secret

Environment Variables

Variable	Purpose
MONGO_URI	MongoDB connection string
PORT	Port used by the Express server
JWT_SECRET	Secret used for JWT authentication

⸻
 Database Configuration

MongoDB connectivity is handled through:

config/db.js

The database connection uses Mongoose:

await mongoose.connect(process.env.MONGO_URI);

If the database connection succeeds, the server logs:

MongoDB connected successfully

If the connection fails, the application reports the error and terminates the process.

This keeps database configuration separate from the main server logic and allows the same application to work both locally and in production.

⸻

 Running the Application

Development mode

The project uses Nodemon for development:

npm run dev

Nodemon automatically restarts the server when source files are changed.

Production/start mode

npm start

This runs:

node server.js

The server uses:

const PORT = process.env.PORT || 5000;

This means:

* 5000 is used during local development if no environment port is provided.
* Render can provide its own PORT environment variable during deployment.

⸻

 API Base URL

Local

http://localhost:5000

Production

After deployment on Render, the API will be available through the Render URL:

https://your-render-service.onrender.com

⸻
 API Routes

API Health / Welcome

GET

/

Example response:

{
  "message": "Welcome to Restaurant Management API"
}

⸻

Authentication

Authentication routes are mounted at:

/

The authentication module contains functionality for user registration and login.

Typical operations include:

POST /register
POST /login

Example registration request:

{
  "username": "example_user",
  "email": "example@email.com",
  "password": "Test@12345"
}

The exact request and response structure should be checked in the authentication route/controller implementation.

⸻
 Restaurant Routes

Restaurant-related APIs are mounted under:

/restaurants

Example:

GET    /restaurants
POST   /restaurants

Additional restaurant operations may be provided depending on the route implementation.

⸻
 Menu Routes

Menu-related APIs are mounted under:

/menu

Example:

GET    /menu
POST   /menu

Additional menu operations may be provided depending on the route implementation.

⸻
 Testing with Postman

The APIs can be tested using Postman.

For a JSON POST request:

1. Select the HTTP method.
2. Enter the API URL.
3. Open Body.
4. Select raw.
5. Select JSON.
6. Enter the request body.
7. Click Send.
8. Check the response status and JSON response.

Example Local Request

POST http://localhost:5000/register

Body:

{
  "username": "testuser",
  "email": "test@example.com",
  "password": "Test@12345"
}

Testing the deployed API

Replace:

http://localhost:5000

with the Render URL:

https://your-render-service.onrender.com

For example:

POST https://your-render-service.onrender.com/register

⸻

Request Flow

The basic request-processing flow is:

Client / Postman
       │
       │ HTTP Request
       ▼
Express.js Server
       │
       │ Route Matching
       ▼
Route
       │
       │
       ▼
Controller / Business Logic
       │
       ▼
MongoDB / Mongoose
       │
       │ Database Result
       ▼
Controller
       │
       ▼
HTTP JSON Response
       │
       ▼
Client / Postman

This architecture keeps HTTP routing, business logic, and database operations organized into separate components.

⸻
 Authentication Flow

The authentication system follows this general process:

User
 │
 │ Register / Login
 ▼
Express API
 │
 ▼
Authentication Route
 │
 ▼
Validate Credentials
 │
 ├── Register → Hash Password → Store User
 │
 └── Login → Verify Password → Generate JWT
                                      │
                                      ▼
                                  Client Token

Passwords are hashed using bcryptjs rather than storing plain-text passwords.

JSON Web Tokens are handled using jsonwebtoken for authentication.

⸻
 Database Architecture

MongoDB is used to store application data.

Mongoose provides the application with:

* MongoDB connection handling
* Schema definitions
* Data validation
* Model-based database operations
* Database queries

The backend separates database configuration from application startup through:

config/db.js

⸻
 Security Considerations

This project follows basic backend security practices:

* Passwords are hashed using bcryptjs
* Authentication uses JWT
* Sensitive configuration is stored in environment variables
* .env should not be committed to GitHub
* Database credentials should never be hard-coded into source files

Example .gitignore:

node_modules/
.env

⸻
 Render Deployment

The project is configured to run on Render as a Node.js Web Service.

Build Command

npm install

Start Command

npm start

Required Environment Variables

In Render, add:

MONGO_URI = your MongoDB connection string
JWT_SECRET = your JWT secret

Render provides the server PORT automatically, while the application already supports it through:

const PORT = process.env.PORT || 5000;

After deployment, Render provides a public API URL.

⸻

GitHub Repository

Repository:

https://github.com/saiyash07/SaiyashPoojariAssignment3RestaurantManagementAPI

⸻
 Git Branching

The project uses Git for version control.

Main branch:

main

Deployment/development branch:

render-deployment

Typical workflow:

Local Development
       │
       ▼
render-deployment
       │
       ▼
GitHub
       │
       ▼
Render Deployment
       │
       ▼
Live API Testing
       │
       ▼
Pull Request
       │
       ▼
main

⸻
 HTTP Status Codes

The API uses standard HTTP response status codes.

Status Code	Meaning
200 OK	Request completed successfully
201 Created	New resource created successfully
400 Bad Request	Invalid or incomplete request
401 Unauthorized	Authentication required or invalid
403 Forbidden	Access denied
404 Not Found	Requested resource/route does not exist
500 Internal Server Error	Server-side error

⸻
 What I Learned

This project helped develop practical understanding of backend development and REST APIs.

Backend Development

* How Node.js runs JavaScript on the server
* How Express.js handles HTTP requests
* How routes are organized
* How JSON request and response bodies work
* How REST APIs are structured

Database

* How MongoDB stores application data
* How Mongoose connects Node.js applications to MongoDB
* How environment variables are used for database configuration
* How backend applications communicate with databases

Authentication

* Password hashing with bcryptjs
* JWT-based authentication
* Secure handling of credentials
* Authentication route design

Development & Deployment

* Using Git and GitHub for source control
* Working with branches
* Testing APIs using Postman
* Preparing a Node.js application for cloud deployment
* Deploying a backend API using Render

⸻
 Future Improvements

Possible future improvements include:

* Complete CRUD operations for all resources
* Improved request validation
* Role-based authorization
* Centralized error-handling middleware
* Pagination and filtering
* Search functionality
* Restaurant-specific menu relationships
* Improved API documentation using Swagger/OpenAPI
* Automated unit and integration tests
* Production logging and monitoring
* Docker support
* CI/CD pipeline

⸻

 Author

Saiyash Poojari

Computer Science Engineering Student

GitHub:
https://github.com/saiyash07

⸻

 Project Status

Status: Development / Academic Assignment

This project was developed as part of a backend/API development assignment to demonstrate REST API development, authentication, MongoDB integration, API testing, Git/GitHub workflow, and cloud deployment.
