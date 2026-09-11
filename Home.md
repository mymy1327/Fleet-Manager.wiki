Welcome to the Fleet-Manager wiki!

**RESTful PHP API Architecture**
The system follows a layered RESTful API architecture running on a Linux server with Apache, PHP, and a MariaDB/MySQL database. A web browser acts as the primary client, with future support for mobile applications using the same API endpoints.

**1. Client Layer**

* Web browser (HTML, CSS, JavaScript, jQuery)
* Sends HTTP POST requests using $.post()
* Receives and processes JSON responses from the API

**2. REST Request Handler**

* Entry point for all API requests
* Validates incoming parameters
* Routes requests to the appropriate service handler
* Returns standardized JSON responses and HTTP status codes

**3. Service Layer**

* Contains the business logic of the application
* Processes client requests
* Applies validation, authorization, and data transformation rules
* Coordinates data access through the database layer

**4. Database Layer**

* Handles all communication with the MariaDB/MySQL database
* Executes SQL queries using secure prepared statements
* Returns structured data objects to the service layer

**5. Response Flow**

* Database returns data to the service layer
* Service layer formats the result
* REST handler generates a JSON response
* Client receives the JSON data and updates the user interface dynamically
* Request flow example

<img width="857" height="627" alt="rest" src="https://github.com/user-attachments/assets/143f548d-26b9-42d3-a19a-417d7d205bfd" />

##Request flow example

Browser (jQuery $.post)
     │
     ▼
REST Request Handler (PHP)
     │
     ▼
Service Layer (Business Logic)
     │
     ▼
Database Layer (PDO/MySQL)
     │
     ▼
MariaDB Database
     │
     ▼
JSON Response
     │
     ▼
Browser UI Update
