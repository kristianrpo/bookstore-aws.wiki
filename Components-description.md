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
- **Purchase:** Allows user to buy books.
- **Payment:** Allows user to have an invoice of the payment.
- **Delivery:** Allows assign deliveries.

# 2. Monolith Application
A **Monolith** refers to the initial application provided as part of the project initiative, where all functionalities are consolidated into a single instance and executed as a single process. This approach contrasts with microservices, which separate different functionalities into independent services for better scalability and maintainability.

## 2.1. Monolith in Objective #1 and Objective #2
### 2.1.1. Objective 1 - Self-Contained Monolith
- **Processing and Storage Together:** In this configuration, the monolithic application handles both the data processing and data storage within the same instance.  
- **Single Process Execution:** All business logic, API endpoints, database management, and static file serving occur within a single runtime environment.  
- **Advantages:** Simplicity in deployment and lower initial infrastructure costs.  
- **Challenges:** Limited scalability, potential single point of failure, and difficulty in isolating issues.  

### 2.1.1. Objective 2 - Decoupled Monolith
- **Separated Storage:** In this phase, the monolithic application continues to handle all processing within a single instance, but the data storage is externalized to AWS-managed services, such as:  
  - **Aurora RDS (MySQL)** for relational data storage.  
  - **EFS (NFS)** for shared file storage.  
- **Improved Scalability:** Offloading data storage to managed services reduces the load on the application instance, allowing for better performance and reliability.  
- **Challenges:** Still maintains a single processing bottleneck, making it less resilient to high traffic or complex workloads. 

# 3. Frontend Application
The **Frontend** is the user-facing component of the platform, responsible for delivering a seamless and interactive user experience. It acts as the visual layer that interacts with the underlying **microservices**, effectively separating the presentation logic from the backend business logic. This approach ensures a clean separation of responsibilities, improving scalability, maintainability, and user experience.
- Built using **Next.js**, a popular **React** framework that provides server-side rendering (SSR), static site generation (SSG), and powerful routing capabilities.  
- **Separation of Concerns:** Isolates the UI logic from backend processing, reducing complexity and promoting a cleaner architecture.  
- **Efficient Data Fetching:** Uses server-side API routes to communicate with individual microservices for authentication, book management, and order processing.  
- **High Performance:** Leverages **Next.js** for optimized page loads, improved SEO, and better user engagement.  
- **Scalable Design:** Easily integrates with additional microservices as the platform grows, without disrupting the frontend codebase.  

It is important to show the use of different technologies thanks to the distributed system (Nextjs, Javascript, Flask, Python...).

# 4. AWS services
To support the application's scalability, reliability, and high availability, several **AWS** services are integrated into the architecture. These services provide essential infrastructure components for networking, storage, and database management, ensuring the application can handle varying levels of traffic while maintaining performance and data integrity.

## 4.1. **Elastic IP (EIP)**  
- **Purpose:** Provides a static, public IP address that can be associated with the application's domain name for consistent access.  
- **Use Case:** Allows the application to have a fixed IP, simplifying DNS management and ensuring uninterrupted access even during instance restarts.  

## 4.2. **Elastic Load Balancer (ELB)**  
- **Purpose:** Distributes incoming traffic across multiple instances to improve fault tolerance and scalability.  
- **Use Case (Objective 2):** Utilized in combination with **Auto-Scaling** to manage load distribution for the monolithic application in VMs, reducing the risk of downtime and improving response times.  

## 4.3. **Auto-Scaling**  
- **Purpose:** Automatically adjusts the number of EC2 instances based on traffic and resource usage, ensuring the application remains responsive during high load.  
- **Use Case:** Automatically adds or removes instances from the ELB target group based on predefined scaling policies.  

## 4.4. **Elastic File System (EFS)**  
- **Purpose:** Provides a scalable, fully managed NFS (Network File System) for storing book images and other static assets.  
- **Use Case:** Shared file storage for the frontend and backend instances, allowing multiple instances to access the same set of image files consistently.  

## 4.5. **Amazon RDS (Aurora MySQL)**  
- **Purpose:** Managed relational database service providing automated backups, high availability, and scalability.  
- **Use Case:** Stores persistent data for books, users, orders, and other platform entities, ensuring data consistency and durability.  
- **Advantages:** Automated maintenance, multi-AZ (availability zone) support, and built-in security features like encryption and IAM integration.  

# 5. NGINX Reverse Proxy
The application uses **NGINX** as a **reverse proxy** to efficiently manage incoming HTTP/HTTPS traffic, ensuring secure, scalable, and flexible routing to the appropriate backend services. This setup is critical for managing the various components of the application, including monolithic instances and microservices.

- An **SSL certificate** is installed on the NGINX server, enabling secure HTTPS communication over port **443**.
- **/objective1/** - Routes traffic to the **Monolith** instance for **Objective 1**, where both processing and storage are contained within the same server.  
- **/objective2/** - Directs requests to the **Elastic Load Balancer (ELB)** for **Objective 2**, which manages a decoupled monolith with external storage (RDS, EFS).  
- **/objective3/** - Forwards traffic to the Docker Swarm cluster for **Objective 3**, which consists of independently scalable microservices.  
