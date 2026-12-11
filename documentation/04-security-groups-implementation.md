# Security Groups Implementation

## 1. Objective

The objective of this practical was to configure separate AWS Security Groups for different components of the multi-tier infrastructure.

Security Groups act as virtual firewalls that control inbound and outbound traffic to AWS resources.

## 2. Security Groups Created

The following Security Groups were created inside the project VPC:

- alb-sg
- app-sg
- bastion-sg
- RDS SG-project
- EFS-sg-Project

## 3. ALB Security Group (alb-sg)

Purpose: Control incoming traffic to the Application Load Balancer.

Inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | Anywhere IPv4 (0.0.0.0/0) |

HTTP traffic from the internet is allowed to reach the load balancer.

No HTTPS inbound rule was configured.

## 4. Application Security Group (app-sg)

Purpose: Control access to the application EC2 instances.

Inbound rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | Security Group ID |
| HTTP | TCP | 80 | Security Group ID |
| NFS | TCP | 2049 | Security Group ID |

The source security group IDs were recorded from the original configuration screenshot.

SSH provides administrative access, HTTP allows application traffic, and NFS supports communication with EFS.

## 5. Bastion Security Group (bastion-sg)

Purpose: Control administrative SSH access to the bastion host.

Inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |

Restricting SSH access to My IP reduces exposure to unauthorized remote access.

## 6. RDS Security Group (RDS SG-project)

Purpose: Control access to the database.

Inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| MySQL/Aurora | TCP | 3306 | app-sg |

Only application instances associated with app-sg are allowed to connect through this rule.

## 7. EFS Security Group (EFS-sg-Project)

Purpose: Allow application instances to communicate with the EFS file system.

Inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| NFS | TCP | 2049 | app-sg |

This rule allows application instances to access shared EFS storage through NFS.

## 8. Validation

The Security Group configuration was reconstructed using the retained AWS console screenshots and configuration details confirmed during the practical.

The original AWS resources have since been terminated. Live validation is therefore not currently available.

## 9. Troubleshooting and Observations

- Separate Security Groups were created for different infrastructure components.
- Database access was restricted to the application Security Group.
- EFS access was restricted to the application Security Group.
- Bastion SSH access was restricted to My IP.
- The application Security Group used Security Group-based sources for its inbound rules.

The original troubleshooting logs were not retained, so unverified errors or resolutions have not been added.

## 10. Final Outcome

Five separate Security Groups were configured to control access to the Application Load Balancer, application EC2 instances, bastion host, RDS database and EFS file system.

This configuration provides component-level traffic control and supports the security design of the multi-tier AWS infrastructure.
