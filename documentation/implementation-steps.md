AWS Three-Tier Architecture – Implementation Steps

1. VPC Creation

Create a custom VPC with CIDR block 10.0.0.0/16.

2. Subnet Configuration

Create public and private subnets across multiple Availability Zones.

3. Internet Gateway

Create and attach an Internet Gateway to the VPC.

4. NAT Gateway

Configure a NAT Gateway in a public subnet for outbound internet access from private subnets.

5. Route Tables

Configure public and private route tables and associate the correct subnets.

6. Security Groups

Configure security groups to control inbound and outbound traffic.

7. EC2 Deployment

Launch EC2 instances for the web and application layers.

8. Application Load Balancer

Create an ALB and configure its target group to distribute incoming traffic.

9. Testing

Access the application using the ALB DNS name and verify the application response.

10. Conclusion

This project demonstrates AWS networking, infrastructure deployment, security configuration and load balancing.
