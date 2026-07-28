# Project 1: Scalable Web Application with ALB and Auto Scaling
 
## Architecture Diagram
 
![Architecture Diagram](./architecture-diagram.jpeg)
 
## Workflow
 
1. Client sends a request, resolved through Route 53.
2. Request goes to CloudFront, which caches static content and is protected by AWS WAF.
3. Traffic enters the VPC through the Internet Gateway and reaches the Application Load Balancer.
4. ALB distributes traffic to EC2 instances (private subnets, both AZs) managed by Auto Scaling Groups.
5. EC2 instances connect to the RDS Multi-AZ database (Primary + Secondary).
6. NAT Gateways give the private EC2 instances internet access for updates.
7. CloudWatch monitors EC2 and RDS, and sends alerts through SNS.
 
