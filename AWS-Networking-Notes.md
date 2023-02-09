## Definitions
- VPC: Virtual private cloud; a virtual data center in the cloud.
- Subnet: Firewall around a set of resources with a defined IP range.  Can have a network ACL to control what gets in and a route table to control where stuff comes in from.
- Internet Gateway: Allows traffic to flow between your VPC and the internet
- Route Tables: Tells traffic within the VPC where to go, and can route traffic OUT of the VPC via an Internet Gateway
  - A local route matching the VPC CIDR block routes traffic within the VPC (10.0.0.0/16 -> Local)
  - A internet route with a wide open CIDR block routes traffic to the internet (0.0.0.0/0 -> Internet Gateway)
- Network Access Control Lists: Controls what traffic can come into a given **subnet**, and by default allows all traffic
- Security Group: Controls what traffic can come into a given EC2 **instance**, and by default only allows TCP on port 22 for SSH.