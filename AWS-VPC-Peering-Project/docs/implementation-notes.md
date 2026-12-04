# Implementation notes

## Scope

This repository documents a console-based AWS VPC Peering project. It is not an Infrastructure-as-Code repository: no Terraform, CloudFormation, or application source code was supplied or created.

## Confirmed configuration recorded during project work

- Region: `ap-southeast-2` (Sydney)
- VPC A: `ewb-vpc-a`, `10.10.0.0/16`
- VPC B: `ewb-vpc-b`, `10.20.0.0/16`
- Peering connection: `pcx-0da634d3846710845` (reported Active)
- A-to-B route: `10.20.0.0/16` via the peering connection
- B-to-A route: `10.10.0.0/16` via the peering connection
- EC2 A private IP: `10.10.2.185`
- EC2 B private IP: `10.20.1.109`
- ICMP inbound source on A: `10.20.0.0/16`
- ICMP inbound source on B: `10.10.0.0/16`
- Ping tests were reported successful in both directions, with 0% packet loss.

## Screenshot limitations

The screenshots in `../screenshots/` were selected from the supplied PDF. The PDF also contained unrelated pages and earlier configuration attempts. Screenshots showing an invalid security-group CIDR, older/incomplete route-table states, and a personal email address were intentionally excluded.

Please capture and add fresh screenshots of:
1. The peering connection showing `Active`.
2. The VPC A private route table showing `10.20.0.0/16` targeting the peering connection.
3. The VPC B private route table showing `10.10.0.0/16` targeting the peering connection.
4. The final inbound ICMP rule in each EC2 security group.
5. The successful ping command and output from EC2 A to EC2 B.
6. The successful ping command and output from EC2 B to EC2 A.
7. The EC2 Instance Connect Endpoint status for each VPC, if endpoint status is part of the required evidence.

Do not label the current screenshot set as proof of these missing final states until the new evidence has been added.
