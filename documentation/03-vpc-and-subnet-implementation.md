# VPC and Subnet Implementation

## 1. Objective

The objective of this practical was to create a custom Virtual Private Cloud (VPC) for the Enterprise AWS Multi-Tier Infrastructure project.

A VPC provides an isolated networking environment to deploy AWS resources securely.

## 2. AWS Environment

- Cloud Provider: Amazon Web Services
- Region: Asia Pacific (Mumbai)
- Region Code: ap-south-1
- Configuration Method: AWS Management Console

## 3. VPC Configuration

The following custom VPC configuration was used:

| Setting | Value |
|---|---|
| VPC CIDR | 10.0.0.0/16 |
| IP Version | IPv4 |
| Region | ap-south-1 |

The CIDR block provides the private IP address range for the project infrastructure.

## 4. Subnet Configuration

Four subnets were created inside the custom VPC.

### Public Subnets

| Subnet | CIDR |
|---|---|
| Public Subnet 1 | 10.0.1.0/24 |
| Public Subnet 2 | 10.0.2.0/24 |

### Private Subnets

| Subnet | CIDR |
|---|---|
| Private Subnet 1 | 10.0.3.0/24 |
| Private Subnet 2 | 10.0.4.0/24 |

## 5. Network Design Explanation

The network was divided into public and private subnets to separate internet-facing resources from internal application components.

Public subnets are intended for resources such as load balancers and controlled administrative access.

Private subnets are intended for internal application servers and database resources.

This design provides better network organization and supports a multi-tier architecture.

## 6. Implementation Procedure

The configuration was performed using the AWS Management Console.

1. Open AWS Management Console.
2. Navigate to the VPC service.
3. Select the Mumbai region (ap-south-1).
4. Open Your VPCs.
5. Create a custom VPC.
6. Enter the IPv4 CIDR block 10.0.0.0/16.
7. Create two public subnets.
8. Create two private subnets.
9. Enter the respective CIDR blocks.
10. Verify that all four subnets belong to the custom VPC.

## 7. Validation

The VPC and subnet configuration was recorded during the practical.

The original AWS resources have since been terminated. Therefore, live AWS validation is not currently available.

Screenshots retained from the practical will be included as implementation evidence.

## 8. Troubleshooting and Observations

The infrastructure was created and later terminated after completing the practical.

The configuration details in this document are reconstructed from the confirmed project information.

Unverified errors and troubleshooting resolutions have not been included.

## 9. Final Outcome

A custom VPC network design was established with:

- One custom VPC.
- Two public subnets.
- Two private subnets.
- Four separate IPv4 CIDR blocks.

This network provides the foundation for the remaining AWS infrastructure components.

Internet Gateway, route tables, security groups and their configurations will be documented separately after verification.
