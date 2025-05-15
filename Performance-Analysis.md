Observing each of the deployed architectures and their approaches, we can say that each has its advantages and disadvantages. The principal differences reside in the following key aspects: scalability, fault tolerance, and resource utilization. Below is an analysis comparing these factors across the three objectives.

### 1. Scalability

Defining scalability as the system’s ability to handle increased workload, we observe the following:

- **Objective 1:** Limited scalability since it relies on a single instance with no load balancing.  
- **Objective 2:** Horizontal scalability through Auto-Scaling Groups and Elastic Load Balancer (ELB), allowing the system to add or remove monolith instances based on demand.  
- **Objective 3:** Highly scalable; individual microservices can scale independently depending on workload (e.g., more instances of the Authentication service during peak login times).  
  - It is important to consider that shared resources like EFS and Aurora RDS may become scalability bottlenecks.

---

### 2. Fault Tolerance and Failover

Fault tolerance is defined as the system’s ability to continue functioning despite failures or interruptions:

- **Objective 1:** Single point of failure; if the instance goes down, the entire system becomes unavailable.  
- **Objective 2:** Load Balancer and Auto-Scaling provide fault tolerance; instances can be replaced automatically. However, if multiple instances fail simultaneously, the system may be temporarily unavailable while new instances are provisioned and configured.  
- **Objective 3:** High fault tolerance due to microservices separation and Docker Swarm orchestration. Failure in one service does not affect the rest of the platform, as Docker Swarm routes load to healthy replicas and can automatically spin up new ones.

---

### 3. Resource Utilization

Resource consumption varies significantly depending on the architecture:

- **Objective 1:** Consumes only the capacity of a single instance.  
- **Objective 2:** Each virtual machine consumes additional resources, increasing total usage proportional to the number of active instances.  
- **Objective 3:** Docker helps optimize resource usage by avoiding unnecessary replicas, but if a component (e.g., frontend) experiences heavy load, it can consume a significant portion of the allocated instance resources.
