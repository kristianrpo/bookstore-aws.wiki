# 1. **Microservices Overview**
The architecture consists of three main microservices: **Authentication**, **Book**, and **Order**. These microservices are designed with high cohesion and low coupling, ensuring each service focuses on a specific set of responsibilities, allowing for independent scaling, easier maintenance, and better fault isolation.
- **High Cohesion:** Each microservice focuses on a single set of related functionalities.  
- **Low Coupling:** Minimal direct dependencies between microservices, promoting independent development and scaling.  
- **Scalability:** Independent scaling of each service based on its specific workload and traffic patterns.  
- **Resilience:** Fault isolation reduces the impact of failures in one service on the overall system.  
- **Security:** Clear separation of authentication from business logic for improved security.

## 1.1. Authentication Microservice
Handles all aspects of user authentication and authorization within the platform. It is responsible for managing user sessions and protecting access to sensitive resources.
- **User Registration:** Allows new users to create accounts on the platform.  
- **User Login:** Authenticates users based on their credentials (e.g., username and password).  
- **User Logout:** Manages the termination of active sessions, removing the associated cookie and token.  
- **User Information Retrieval:** Provides details about the currently logged-in user based on the active session cookie, including profile data and permissions.  

## 1.2. Book Microservice
Manages the lifecycle of books on the platform, including listing, creation, modification, and deletion of book records.
- **Catalog Management:** Retrieve the entire list of books available on the platform.  
- **User Books Management:** Retrieve all books associated with a specific user.  
- **Book Creation:** Allow users to add new books to the platform, including metadata and associated images.  
- **Book Details:** Fetch detailed information about a specific book, including its title, author, description, and related data.  
- **Book Updates:** Modify the details of an existing book.  
- **Book Deletion:** Remove a book from the catalog.  
- **Image Management:** Retrieve the filename of the image associated with a book for display in the frontend.  

## 1.3. Order Microservice
Manages all aspects of order processing, including payment, delivery, and purchase history for books on the platform.
- ** Purchase: ** Allows user to buy books.
- ** Payment: ** Allows user to have an invoice of the payment.
- ** Delivery: ** Allows assign deliveries.
