[Uploading README.md…]()
# AWS VPC Peering: Private EC2 Communication

A beginner-friendly AWS networking project demonstrating how two separate Amazon Virtual Private Clouds (VPCs) can communicate privately through a VPC Peering connection.

> **Project type:** AWS Console implementation  
> **AWS Region:** Asia Pacific (Sydney) — `ap-southeast-2`  
> **Status:** Networking implementation completed; repository evidence is being organized.

## 1. Project objective

Create two VPCs with non-overlapping IPv4 CIDR ranges, place an EC2 instance in a private subnet in each VPC, connect the VPCs using VPC Peering, configure routes and security groups, and verify private communication in both directions.

## 2. Architecture

![AWS VPC Peering architecture](architecture/aws-vpc-peering-architecture.svg)

The two VPCs use separate CIDR ranges:

- **VPC A:** `10.10.0.0/16`
- **VPC B:** `10.20.0.0/16`

The peering connection allows private traffic between the VPC CIDR ranges. Each private route table contains a route to the other VPC through the same peering connection.

## 3. AWS resources

| Resource | VPC A | VPC B |
|---|---|---|
| VPC name | `ewb-vpc-a` | `ewb-vpc-b` |
| VPC ID | `vpc-030a4c0b947f5c5bb` | `vpc-0852383a138ab9602` |
| IPv4 CIDR | `10.10.0.0/16` | `10.20.0.0/16` |
| Private subnet | `ewb-a-private` | `ewb-b-private` |
| Private subnet ID | `subnet-025547d1e0fb235c0` | `subnet-0a7b69012edeb9faa` |
| EC2 instance | `ewb-ec2-a` | `VPC-B-EC2` |
| EC2 instance ID | `i-07077c9c50dfac112` | `i-061847b82f64b377c` |
| Private IP | `10.10.2.185` | `10.20.1.109` |
| Security group ID | `sg-042ace61dfb27dc7c` | `sg-071b0bca596579a14` |
| Private route table | `ewb-rt-a-private` | `ewb-rt-b-private` |
| Route table ID | `rtb-01fc522dac442417a` | `rtb-0754854ee945aedf2` |

### VPC Peering connection

- **Peering connection ID:** `pcx-0da634d3846710845`
- **Requester:** VPC A
- **Accepter:** VPC B
- **Reported status:** Active

### EC2 access

The instances are in private subnets and have no public IP addresses. EC2 Instance Connect Endpoints were used to access the instances for testing.

- VPC A endpoint: `eice-0bd8ad2011222b1fd`
- VPC B endpoint: `eice-04ae4f444ca0e726c`

## 4. Route table configuration

The following routes were confirmed during the project:

| Route table | Destination CIDR | Target |
|---|---|---|
| VPC A private route table | `10.20.0.0/16` | `pcx-0da634d3846710845` |
| VPC B private route table | `10.10.0.0/16` | `pcx-0da634d3846710845` |

These routes direct traffic for the other VPC through the peering connection. The local VPC routes are also present by default.

## 5. Security group configuration

To permit the ICMP echo traffic used for the connectivity test:

| Security group | Inbound rule | Source |
|---|---|---|
| VPC A EC2 security group | All ICMP - IPv4 | `10.20.0.0/16` |
| VPC B EC2 security group | All ICMP - IPv4 | `10.10.0.0/16` |

For a production environment, restrict rules to the minimum required protocol and source ranges. ICMP access is included here for the ping demonstration.

## 6. Connectivity testing

The project testing recorded successful ping results in both directions:

**From EC2 A to EC2 B**
```bash
ping -c 4 10.20.1.109
```
Result: 4 packets transmitted, 4 received, 0% packet loss.

**From EC2 B to EC2 A**
```bash
ping -c 4 10.10.2.185
```
Result: 4 packets transmitted, 4 received, 0% packet loss.

## 7. Implementation workflow

1. Create VPC A with CIDR `10.10.0.0/16`.
2. Create VPC B with CIDR `10.20.0.0/16`.
3. Create private subnets in both VPCs.
4. Launch one EC2 instance in each private subnet.
5. Create a VPC Peering connection from VPC A to VPC B.
6. Accept the peering request from VPC B and verify that it is Active.
7. Add the peer VPC CIDR route to each private route table, targeting the peering connection.
8. Configure the EC2 security groups to permit the ICMP test traffic from the opposite VPC CIDR.
9. Use EC2 Instance Connect Endpoints to access the private instances.
10. Ping each instance from the other and verify packet loss.

## 8. Repository contents

```text
AWS-VPC-Peering-Project/
├── README.md
├── architecture/
│   └── aws-vpc-peering-architecture.svg
├── docs/
│   └── implementation-notes.md
└── screenshots/
    ├── SCREENSHOT_INDEX.md
    ├── 01-vpc-a-details.png
    ├── 02-vpc-b-details.png
    ├── 03-vpc-list.png
    ├── 04-ec2-b-private-networking.png
    ├── 05-ec2-instances-running.png
    └── 06-internet-gateways.png
```

## 9. Screenshot evidence note

The screenshots currently included are curated from the supplied PDF and have been redacted to hide browser account identifiers and account-owner information. They show the VPC details, VPC list, EC2 networking/running state, and Internet Gateways.

The supplied PDF did **not** contain clear final-state screenshots for the active peering connection, both final private route tables, both final ICMP security-group rules, both successful ping sessions, or both endpoint statuses. The project work recorded these outcomes, but please add fresh screenshots of those final states before presenting the repository as fully evidenced. See [`screenshots/SCREENSHOT_INDEX.md`](screenshots/SCREENSHOT_INDEX.md).

## 10. Learning outcomes

- Understanding VPCs and IPv4 CIDR blocks
- Creating private subnets and launching EC2 instances
- Establishing VPC Peering between non-overlapping networks
- Configuring route tables for cross-VPC traffic
- Configuring security groups for controlled ICMP testing
- Accessing private EC2 instances using EC2 Instance Connect Endpoints
- Testing private network connectivity with `ping`

## 11. Cleanup reminder

AWS resources may incur charges depending on their configuration and usage. When you have finished any required demonstration or evaluation, review the resources in the AWS Console and remove only the resources you no longer need, following your organization's instructions. Do not delete resources before your project evaluation if they are still required.

---

**Author:** Project learner  
**Project:** AWS VPC Peering — Private EC2 Communication
