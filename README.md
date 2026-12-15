# AWS VPC Peering Lab

A hands-on AWS networking project demonstrating private communication between two Amazon Virtual Private Clouds (VPCs) using VPC Peering, route tables, EC2 instances, security groups and a bastion host.

## Objectives

- Design two VPCs with non-overlapping CIDR ranges.
- Establish a VPC peering connection.
- Configure reciprocal routes for private connectivity.
- Use a bastion host as a controlled entry point to a private subnet.
- Apply security-group rules for required traffic only.

## Network topology

~~~text
Administrator
     |
Bastion Host (10.10.1.10)
     |
VPC A: 10.10.0.0/16
  |-- Public subnet:  10.10.1.0/24
  |-- Private subnet: 10.10.2.0/24
        |-- App-A: 10.10.2.10
     |
 VPC Peering
     |
VPC B: 10.20.0.0/16
  |-- App-B: 10.20.1.10
~~~

## Lab addressing plan

| Component | CIDR / private IP |
|---|---|
| VPC A | 10.10.0.0/16 |
| VPC A public subnet | 10.10.1.0/24 |
| Bastion host | 10.10.1.10 |
| VPC A private subnet | 10.10.2.0/24 |
| App-A | 10.10.2.10 |
| VPC B | 10.20.0.0/16 |
| App-B | 10.20.1.10 |

These values describe the lab plan. Confirm deployed AWS resources and route tables before reusing them.

## Concepts covered

Amazon VPC, subnet design, VPC peering, route tables, EC2 networking, bastion-host access, security groups and private IP troubleshooting.

## Implementation workflow

1. Create both VPCs and their subnets.
2. Launch the bastion and application EC2 instances.
3. Request and accept the peering connection.
4. Add reciprocal routes to the relevant route tables.
5. Configure security groups for the required traffic.
6. Test private connectivity and troubleshoot routing or security-group issues.

## Project resources

- [Repository](https://github.com/eswarc440-lgtm/EWB-AWS-VPC-Peering)
- [Project demonstration](https://drive.google.com/file/d/1TDjHjTIXCKX_4DxXvPcJrpXFTR3WL7ZD/view?usp=drive_link)
- [Screenshots and project images](https://drive.google.com/drive/folders/1Ih4VyG17SVpJH2dWBdrWzZ9wNR8CEJrR?usp=drive_link)
- [Project document](ORIGINAL-VPC.docx)

## Security note

Do not expose private application instances directly to the internet. Restrict bastion access to trusted administrator IP ranges and allow only the ports required for the lab.
