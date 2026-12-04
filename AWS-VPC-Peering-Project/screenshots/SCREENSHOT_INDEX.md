# Extracted AWS VPC Peering screenshots

These images were extracted from `scree29.pdf` and lightly redacted to hide browser account identifiers / account-owner information.

## Included images

- `screenshots/01-vpc-a-details.png` — PDF page 24 — VPC A details and CIDR 10.10.0.0/16
- `screenshots/02-vpc-b-details.png` — PDF page 107 — VPC B details and CIDR 10.20.0.0/16
- `screenshots/03-vpc-list.png` — PDF page 109 — both project VPCs listed as Available
- `screenshots/04-ec2-b-private-networking.png` — PDF page 34 — EC2 B in private subnet with private IP 10.20.1.109 and no public IP
- `screenshots/05-ec2-instances-running.png` — PDF page 50 — both EC2 instances Running, t3.micro, status checks passed
- `screenshots/06-internet-gateways.png` — PDF page 71 — Internet Gateway list showing ewb-igw-a and ewb-igw-b attached

## Important evidence gaps

The PDF contains many unrelated pages and several earlier/incomplete AWS configuration attempts. I deliberately did **not** include screenshots that show incorrect or incomplete settings. In particular, the following final-state evidence was not clearly present in the inspected PDF pages:

- Active VPC Peering connection showing the final peering ID and Active status
- Final VPC A private route table with `10.20.0.0/16` routed to the peering connection
- Final VPC B private route table with `10.10.0.0/16` routed to the peering connection
- Correct final inbound ICMP security-group rules for both VPCs
- Successful ping output in both directions showing 0% packet loss
- EC2 A private IP detail (`10.10.2.185`)
- EC2 Instance Connect Endpoint Available status screenshots

These results were confirmed in our earlier project work, but a screenshot of the confirmation is not the same as having a visible evidence image in this PDF. Please capture fresh AWS Console / terminal screenshots for these items before claiming they are evidenced in GitHub.

## Do not upload

The PDF also contains unrelated pages, an earlier security-group edit with an invalid CIDR, older route-table states that do not show the final peering routes, and a terminal page displaying a personal email address. Those pages are excluded.
