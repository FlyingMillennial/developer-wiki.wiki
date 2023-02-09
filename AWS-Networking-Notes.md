## Definitions
- VPC: Virtual private cloud; a virtual data center in the cloud.
- Subnet: Firewall around a set of resources with a defined IP range.  Can have a network ACL to control what gets in and a route table to control where stuff comes in from.
- Internet Gateway: Allows traffic to flow between your VPC and the internet
- Route Tables: Tells traffic where to go within your VPC (between subnets)
- Network Access Control Lists: Controls what traffic can come into a given subnet
- Security Group: Controls what traffic can come into a given EC2 instance