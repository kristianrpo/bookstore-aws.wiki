## 1. Architectural Deployment Diagram
### 1.1. Image

<div align="center">

![Architectural Diagram](https://github.com/user-attachments/assets/fb59c162-e486-4b3c-8259-cbc82c207b87)


[You can find the architectural diagram here (looking for the project #2 frame)](https://miro.com/welcomeonboard/RFdVTWhDeTNqUnJ4UWVBMlNEbDFDOEQ5UjZCcWNPekRrbDBjNzdGSGUyMVhDaFVFWmdBSDljSG9OenhDT1MwTjhOdU9keSsvZmxVRFJwOHA3TVF1TzVpTnZaSUF6Y1JLYUFaMktYMlh4cGhUbGFENjJXZmN1blpVN09sNTA0VnNhWWluRVAxeXRuUUgwWDl3Mk1qRGVRPT0hdjE=?share_link_id=149049422383)


</div>

### 1.2. Explanation
This diagram represents a cloud architecture hosted on AWS Cloud, specifically within a Virtual Private Cloud (VPC). It integrates a combination of monolithic, scaled monolithic, and microservices-based architectures, providing a clear path for secure communication and scalability. It utilizes key AWS services like EC2 instances, Auto-Scaling, Load Balancers (ELB), Docker Swarm, and persistent storage using Aurora RDS (MySQL DB) and EFS (NFS) for shared file storage. Additionally, the architecture uses a domain connected to an Elastic IP, secured through an NGINX reverse proxy with an SSL certificate.

Users connect to the system through the NGINX reverse proxy. Depending on the path parameter in the URL (Objective 1, Objective 2, Objective 3), the proxy directs traffic to the appropriate part of the architecture:

- **Objective 1:** The entire application is contained within a single instance, handling both processing and data storage independently.
- **Objective 2:** The NGINX proxy forwards requests to an Elastic Load Balancer (ELB), which then routes traffic to the optimal monolithic instance in the auto-scaling group. Auto-scaling monitors the performance of these instances to adjust capacity as needed. These monoliths use Aurora RDS (MySQL) for persistent data management and EFS for storing book images.
- **Objective 3:** Traffic is directed to the Node Manager that orchestrates a Docker Swarm cluster. The Docker Swarm Load Balancer determines which container within the worker nodes should handle each request. These nodes host containers for various services, including Frontend, Microservice Auth, Microservice Book, and Microservice Order. The worker nodes connect to EFS for shared file storage and to the Aurora MySQL DB for persistent data.

The security group for this architecture allows the following ports:

- 443 -> HTTPS (Secure web access)
- 80 -> HTTP (Web traffic)
- 22 -> SSH (Remote management)
- 4789 -> VXLAN (Overlay network for Docker Swarm)
- 7946 -> GOSSIP (Distributed communication for Docker Swarm)
- 2377 -> SWARM MANAGER (Cluster management)
- 3306 -> MySQL/Aurora (Database access)
- 4000 -> Frontend service
- 5000 -> Microservice Auth
- 5001 -> Microservice Book
- 5002 -> Microservice Order

## 2. Architectural Microservice Diagram
### 2.1. Image

<div align="center">

![Architectural Microservices Diagram](https://github.com/user-attachments/assets/fe8e0290-feb0-496f-a6a8-1328b8ea5623)


[You can find the architectural diagram here (looking for the project #2 frame)](https://miro.com/welcomeonboard/RFdVTWhDeTNqUnJ4UWVBMlNEbDFDOEQ5UjZCcWNPekRrbDBjNzdGSGUyMVhDaFVFWmdBSDljSG9OenhDT1MwTjhOdU9keSsvZmxVRFJwOHA3TVF1TzVpTnZaSUF6Y1JLYUFaMktYMlh4cGhUbGFENjJXZmN1blpVN09sNTA0VnNhWWluRVAxeXRuUUgwWDl3Mk1qRGVRPT0hdjE=?share_link_id=149049422383)

</div>

### 2.2. Explanation
This diagram presents the internal structure of a Microservice built using Python (Flask) with SQLAlchemy (ORM) for database interaction and JSON for data exchange with external applications. It follows a clean layered architecture that separates concerns effectively, making the service more maintainable and scalable.

1. **External Application Layer**
    - An External Application communicates with the microservice via HTTP, sending JSON requests and receiving JSON responses.
    - This layer represents any external client (web, mobile, or another service) that consumes the API exposed by this microservice.

2. **Interface Adapters Layer**
    - Controller: This is the entry point for external requests. It receives the JSON payload from the external application, validates the data (often using schemas), and forwards it to the appropriate service layer. Finally, return the result.
    - Schemas: Define the structure of the incoming and outgoing JSON data, ensuring consistency and proper data validation before processing.

3. **Services Layer**
    - Implementation: Contains the core business logic of the microservice. It acts as a bridge between the controllers and the database layer.
    - Define the contracts for the services, outlining the available methods and expected behaviors without specifying the internal logic. This separation allows for better testing and flexibility.

4. **Database Layer**
    - Repositories: Handle the actual data persistence and retrieval operations. They abstract the database access logic, ensuring a clean separation from the business logic.
    - Entities: Represent the data models used within the microservice, typically mapped to database tables through SQLAlchemy (ORM).
    - Interfaces: Define the contracts for repository methods, allowing the database access layer to be easily swapped or modified without impacting the rest of the service.

5. **Database Integration**
    - The microservice uses SQLAlchemy (ORM) for interacting with a MySQL database. This approach simplifies database operations by using Python objects instead of raw SQL queries, providing better maintainability and portability.

6. **Control Flow and Dependencies**
    - Request from the external application is received by the Controller.
    - Controller validates and forwards the request to the Service Implementation.
    - Service Implementation interacts with the Repositories for data persistence or retrieval.
    - Repositories access the database through SQLAlchemy, returning the results to the Service Implementation.
    - The Service Implementation processes the data and sends it back to the Controller.
The Controller returns the final JSON response to the external application.



## 3. Architectural Frontend Diagram
### 3.1. Image

<div align="center">

![Architectural Frontend Diagram](https://github.com/user-attachments/assets/3b3792e3-fce3-4210-83f5-ed5f493d2435)


[You can find the architectural diagram here (looking for the project #2 frame)](https://miro.com/welcomeonboard/RFdVTWhDeTNqUnJ4UWVBMlNEbDFDOEQ5UjZCcWNPekRrbDBjNzdGSGUyMVhDaFVFWmdBSDljSG9OenhDT1MwTjhOdU9keSsvZmxVRFJwOHA3TVF1TzVpTnZaSUF6Y1JLYUFaMktYMlh4cGhUbGFENjJXZmN1blpVN09sNTA0VnNhWWluRVAxeXRuUUgwWDl3Mk1qRGVRPT0hdjE=?share_link_id=149049422383)

</div>

### 3.2. Explanation
This diagram outlines the frontend architecture of a web application built using **Next.js**, **React**, **Node.js**, **TypeScript**, **JavaScript**, and **Bootstrap**. The client interacts with the application through a web browser (such as **Google Chrome**) or mobile device using **HTTP/HTTPS** protocols to request resources and receive responses (we are not including nginx proxy inverse to simplificate diagram, but it is an intermediary).

**Client**  
Represents the end-user devices (computers, smartphones) interacting with the application via a web browser.  
The client sends HTTP/HTTPS requests to the server and receives **HTML**, **CSS**, **JavaScript**, and **Image** files in response.

**Frontend Application (Next.js)**
- **App Layer:**  
  - **Pages:** Handle routing and contain the views that the client can access directly through URLs.  
  - **Components:** Reusable UI elements that are imported and used within pages.  
  - **API:** Backend endpoints within the Next.js application itself. These APIs are part of the server-side code and facilitate data fetching or backend logic directly from the frontend server.

- **Constants Layer:**  
  - **API URLs:** Define the endpoints for interacting with microservices.  
  - **Application URLs:** Store the routes and paths used within the application, keeping the navigation logic consistent and manageable.

**Data Flow and Communication**  
- The client (with an intermediary nginx reverese proxy) sends a request (HTTP/HTTPS) to the **Next.js server**.  
- The server, using **server.js**, determines the appropriate response:  
  - If the request is for a page, it routes the client to the correct **Page** within the **App Layer**.  
  - If the request requires data processing or backend interaction, it routes the request to the **REST API**.
  - If the request requires NFS images, it retrieves the dynamic images.
- The **API** then interacts with external services, formats the response as JSON, and sends it back to the client.  
- Pages dynamically load **Components** to display the content.  
- **Constants** are used throughout the application to ensure consistent URL references.  






