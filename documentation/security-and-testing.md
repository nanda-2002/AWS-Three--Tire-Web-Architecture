Security and Testing – AWS Three-Tier Architecture

1. Security Configuration

Security Groups

- Configure security groups to control inbound and outbound traffic.
- Allow HTTP traffic through the Application Load Balancer.
- Allow application traffic from the ALB security group to private EC2 instances.
- Restrict SSH access to trusted IP addresses.

Network Security

- Use public subnets for internet-facing resources.
- Keep application instances in private subnets.
- Use NAT Gateway for outbound internet access from private resources.

2. Testing

VPC Testing

Verify VPC and subnet configuration.

EC2 Testing

Check EC2 instance status and application availability.

Load Balancer Testing

Verify target group health checks.

Website Testing

Access the website using the ALB DNS name.

3. Expected Results

- Secure network communication.
- Traffic distribution through ALB.
- Application instances isolated in private subnets.
- Improved availability and scalability.

4. Conclusion

This project demonstrates AWS networking, security configuration, EC2 deployment and load balancing.
