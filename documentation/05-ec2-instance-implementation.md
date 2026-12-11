cat > documentation/05-ec2-instance-implementation.md <<'EOF'
# EC2 Instance Implementation

## 1. Objective

The objective of this practical was to deploy two EC2 instances as part of the Enterprise AWS Multi-Tier Infrastructure project.

One instance was configured as a Bastion Host and the other as an Application Server.

## 2. AWS Environment

- Cloud Provider: Amazon Web Services
- Region: Asia Pacific (Mumbai)
- Region Code: ap-south-1
- Operating System: Amazon Linux 2023
- Configuration Method: AWS Management Console

## 3. EC2 Instance Configuration

| Configuration | Bastion EC2 | Application EC2 |
|---|---|---|
| AMI | Amazon Linux 2023 | Amazon Linux 2023 |
| Instance Type | t3.micro | t3.micro |
| Subnet | Public | Private |
| Public IP | Enabled | Disabled |
| Security Group | bastion-sg | app-sg |
| Key Pair | Separate key | Separate key |
| Root EBS | Default | Default |

## 4. Bastion Host

The Bastion EC2 instance was deployed in a public subnet.

It was intended to provide an administrative access point for managing resources inside the private network.

The bastion-sg security group was attached to this instance.

SSH access was restricted to the administrator's IP address.

## 5. Application Server

The Application EC2 instance was deployed in a private subnet without a public IP address.

The app-sg security group was attached to this instance.

Apache HTTP Server was configured using EC2 User Data during instance launch.

## 6. User Data Script

The original User Data script was not retained.

The following is a reconstructed example based on the Apache configuration used in the practical.

```bash
#!/bin/bash
dnf update -y
dnf install httpd -y
systemctl start httpd
systemctl enable httpd
echo "<h1>Enterprise AWS Multi-Tier Application</h1>" > /var/www/html/index.html
