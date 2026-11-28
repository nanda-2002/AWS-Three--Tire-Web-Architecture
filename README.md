AWS Three-Tier Web Architecture Setup

Project Overview

Designed and implemented a three-tier web architecture using Amazon Web Services (AWS) to provide a scalable, secure, and highly available infrastructure.

AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Internet Gateway (IGW)
- NAT Gateway
- Route Tables
- Security Groups
- Amazon EC2
- Application Load Balancer (ALB)
- Target Groups

Architecture

The architecture separates the infrastructure into three logical tiers:

1. Presentation Tier: Handles incoming user requests through the web layer.
2. Application Tier: Processes application requests using EC2 instances.
3. Database Tier: Stores application data using a database service such as Amazon RDS, if configured.

Implementation Steps

1. Created a custom VPC with CIDR block 10.0.0.0/16.
2. Created six subnets: three public and three private.
3. Attached an Internet Gateway to the VPC.
4. Created a NAT Gateway in a public subnet.
5. Configured public and private route tables.
6. Created security groups.
7. Launched EC2 instances in public and private subnets.
8. Created a Target Group.
9. Configured an Application Load Balancer.
10. Tested application access using the ALB DNS name.

Key Learning Outcomes

- AWS networking and VPC configuration
- Public and private subnet management
- Internet and NAT Gateway configuration
- Security Group configuration
- EC2 deployment
- Application Load Balancing

Conclusion

This project demonstrates practical AWS networking and infrastructure deployment skills, with a focus on security, scalability, and availability.

AWS Architecture Diagram
![AWS Three Tier Architecture](./three%20tire%20web%20architecture.jpeg)

Project Documentation

- "Implementation Steps" (documentation/implementation-steps.md)
- "Security and Testing" (documentation/security-and-testing.md)
- "Architecture Diagram" (three%20tire%20web%20architecture.jpeg)

Skills Demonstrated

- Amazon VPC
- Public and Private Subnets
- Amazon EC2
- Application Load Balancer
- Internet Gateway
- NAT Gateway
- AWS Security Groups
- AWS Networking

Author

Gogula Nanda Kumar

GitHub: https://github.com/nanda-2002
