# VPC-Traffic-Flow-and-Security[README (vpc2).md](https://github.com/user-attachments/files/22728839/README.vpc2.md)
<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Traffic Flow and Security

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-security)

**Author:** Esther Moaweni  
**Email:** moaweniesther@gmail.com

---

## VPC Traffic Flow and Security

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-networks-security_92b0b0b4)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is a virtual private cloud service that allows you to create a logically isolated network within AWS to host your resources. It is useful because it provides control over network configuration, enhances security through isolation and access controls.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create an isolated virtual network with public and private subnets, configure routing and security controls, and establish secure internet connectivity for my cloud resources.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was how many layers of security and routing configuration are needed to make a subnet truly public and secure, from route tables to internet gateways, security groups and NACLs all working together.

### This project took me...

This project took me about 3 hours to complete

---

## Route tables

Route tables are sets of rules that determine where network traffic from your subnet or gateway is directed.

Route tables are needed to make a subnet public because they contain the route that directs internet-bound traffic (0.0.0.0/0) to the internet gateway, enabling resources in the subnet to communicate with the internet.

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-networks-security_0a07b191)

---

## Route destination and target

Routes are defined by their destination and target, which means the destination specifies which traffic the route applies to (based on IP address range) and the target specifies where that traffic should be sent (such as an internet gateway, NAT gateway or local VPC).

The route in my route table that directed internet-bound traffic to my internet gateway had a destination of 0.0.0.0/0 and a target of igw-0ad78d5d9bbde5fe4

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-networks-security_0a07b191)

---

## Security groups

Security groups are virtual firewalls that control inbound and outbound traffic at the instance level using stateful allow rules.

### Inbound vs Outbound rules

Inbound rules are rules that control incoming traffic to an instance, specifying which sources and protocols are allowed to connect.
I configured an inbound rule that allows HTTP traffic (port 80) from any IP address (0.0.0.0/0), enabling public web access to the instance.

Outbound rules are rules that control outgoing traffic from an instance.
By default, my security group's outbound rule allows all traffic to all destinations (0.0.0.0/0), permitting the instance to initiate connections to any external resource.

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-networks-security_92b0b0b4)

---

## Network ACLs

Network ACLs are stateless firewalls that operate at the subnet level, controlling inbound and outbound traffic using numbered allow and deny rules that are evaluated in ascending order.

### Security groups vs. network ACLs

The difference between a security group and a network ACL is that security groups operate at the instance level and are stateful with only allow rules, while network ACLs operate at the subnet level and are stateless with both allow and deny rules evaluated in order.

---

## Default vs Custom Network ACLs

### Similar to security groups, network ACLs use inbound and outbound rules

By default, a network ACL's inbound and outbound rules will allow all traffic for the default NACL.

In contrast, a custom ACL’s inbound and outbound rules are automatically set to deny all traffic.

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-networks-security_4faeb056)

---

## Tracking VPC Resources

I deployed three VPC resources: a VPC , an internet gateway , and a security group .
 I created additional resources like a subnet and a route table. Instead of my usual region, I used us-east-2. Teams would use multiple regions to enhance fault tolerance, ensure business continuity and optimize performance for users across different geographies.

EC2 Global View is a tool where you can find your EC2 and VPC resources across all AWS Regions from a single dashboard, I could even narrow down my search by region. Without EC2 Global View, you'd have to you'd have to manually switch between regions in the AWS Management Console or use AWS CLI commands to query resources in each region individually, which is time-consuming and prone to errors.

I'd use EC2 Global View again to quickly monitor and manage all my EC2 and VPC resources across multiple regions from a single dashboard, ensuring efficient oversight and streamlined operations.

![Image](http://learn.nextwork.org/daring_silver_jolly_badger/uploads/aws-networks-security_b03ea6162)

---

---
