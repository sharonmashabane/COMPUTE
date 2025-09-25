# COMPUTE

> What Compute Means in the Cloud

In cloud computing, compute refers to the processing power required to run applications, workloads, and systems. Instead of running workloads on physical servers you own, AWS provides virtual servers and managed compute services that you can scale on-demand.

> Key AWS Compute Services
1. Amazon EC2 (Elastic Compute Cloud)

Virtual servers in the cloud.

Flexible: choose OS, instance type, memory, CPU, networking.

Features: auto scaling, load balancing, security groups.

Use cases: web servers, applications, custom software, databases.

2. Amazon EC2 Auto Scaling

Automatically adds/removes EC2 instances based on demand.

Ensures performance and cost-efficiency.

Use cases: websites or apps with fluctuating traffic.

3. Elastic Load Balancing (ELB)

Distributes traffic across multiple EC2 instances.

Improves fault tolerance and availability.

Use cases: large-scale web applications, APIs.

4. AWS Lambda (Serverless Compute)

Run code without managing servers.

Pay only for the compute time you use (per request).

Use cases: event-driven apps, automation, backend for mobile/web apps.

5. Amazon ECS (Elastic Container Service)

Run and manage Docker containers.

Integrates with EC2 or AWS Fargate.

Use cases: microservices, containerized apps.

6. Amazon EKS (Elastic Kubernetes Service)

Managed Kubernetes for running containers.

Simplifies scaling and securing containerized apps.

Use cases: enterprise container orchestration.

7. AWS Fargate

Serverless compute for containers.

No need to manage EC2 instances; AWS provisions compute.

Use cases: modern microservices and container-based apps.

8. AWS Lightsail

Simplified compute service with pre-configured environments.

Includes server, storage, networking, and DNS.

Use cases: small websites, test environments, blogs.

> Key Concepts Learned

Scalability → Ability to scale compute resources up or down based on demand.

Elasticity → Resources can expand or shrink automatically.

Serverless → No server management; focus only on code.

High Availability → Compute resources run across multiple Availability Zones.

Cost Efficiency → Pay-as-you-go, reserved instances, spot instances.

> Hands-On Labs I Practiced

Launched an EC2 instance, connected via SSH, and installed a web server.

Configured Auto Scaling Groups and Load Balancers.

Deployed a simple function with AWS Lambda.

Ran a container with ECS Fargate.

> Reflections

Compute is the heart of cloud workloads — everything runs on it.

I learned that choosing the right compute option (EC2, Lambda, Fargate) depends on cost, scalability, and control needs.

Serverless computing (Lambda, Fargate) reduces management overhead, but EC2 provides maximum flexibility.

Understanding compute also helped me see how it connects with storage, networking, and databases in AWS.
