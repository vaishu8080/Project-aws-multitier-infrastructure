# Internet Gateway, NAT Gateway and Route Tables

## 1. Objective

The objective of this practical was to configure internet connectivity and routing for the custom AWS VPC.

An Internet Gateway was attached to the VPC to provide internet connectivity to public subnet resources. Separate route tables were created to control traffic between public and private subnets.

A NAT Gateway was also configured to allow private subnet resources to initiate outbound internet connections without requiring direct public internet exposure.

## 2. Environment

- Cloud Provider: Amazon Web Services
- Region: ap-south-1 (Mumbai)
- VPC CIDR: 10.0.0.0/16
- Configuration Method: AWS Management Console

## 3. Internet Gateway Configuration

An Internet Gateway (IGW) was created and attached to the custom VPC.

The Internet Gateway acts as a connection between the VPC and the internet.

It is used by resources in public subnets when the required routing and security configurations are in place.

## 4. Route Table Configuration

Two separate route tables were created.

### Public Route Table

The public route table was configured with the following routes:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

The default route sends internet-bound traffic through the Internet Gateway.

The public route table was associated with the public subnets.

### Private Route Table

A separate route table was created for private subnets.

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | NAT Gateway |

The NAT Gateway allows resources in private subnets to initiate outbound internet connections while avoiding direct inbound internet routing to those resources.

The private route table was associated with the private subnets.

## 5. NAT Gateway Configuration

A NAT Gateway was created for private subnet internet access.

The NAT Gateway was configured in a public subnet.

It uses the Internet Gateway to communicate with external networks.

Private subnet resources use the NAT Gateway as their default route for outbound internet traffic.

## 6. Implementation Procedure

The configuration was performed through the AWS Management Console.

1. Open the VPC service in the Mumbai region.
2. Navigate to Internet Gateways.
3. Create an Internet Gateway.
4. Attach the Internet Gateway to the custom VPC.
5. Navigate to Route Tables.
6. Create a separate public route table.
7. Add 0.0.0.0/0 with the Internet Gateway as the target.
8. Associate the public route table with the two public subnets.
9. Create a separate private route table.
10. Create a NAT Gateway in a public subnet.
11. Allocate and associate an Elastic IP with the NAT Gateway.
12. Add 0.0.0.0/0 with the NAT Gateway as the target in the private route table.
13. Associate the private route table with the two private subnets.

## 7. Technical Explanation

An Internet Gateway provides internet connectivity for public subnet resources when they have suitable public IP addressing and security rules.

A NAT Gateway allows private subnet resources to initiate outbound internet connections.

Separate route tables help control network traffic according to the purpose of each subnet.

## 8. Validation

The Internet Gateway attachment, separate route tables, public internet route and private NAT route were part of the completed practical.

The original AWS resources have since been terminated. Live validation is therefore not currently available.

Retained screenshots will be used as supporting evidence.

## 9. Troubleshooting and Observations

The original resources are no longer active.

Specific error messages and troubleshooting resolutions have not been reconstructed, so they are not recorded as completed troubleshooting activities.

## 10. Final Outcome

The VPC networking design included:

- One attached Internet Gateway.
- One public route table.
- One private route table.
- A NAT Gateway in a public subnet.
- A default internet route through the Internet Gateway.
- A default private subnet route through the NAT Gateway.

This configuration established the routing foundation for the multi-tier AWS infrastructure.

