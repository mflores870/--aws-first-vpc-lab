# AWS First VPC Lab

A guided AWS Academy lab from my NETC 3301 coursework. I created a virtual private cloud (VPC) and reviewed its resource map to understand how the network components connect.

## What I practiced

- Created a VPC using the AWS VPC workflow.
- Reviewed public and private subnets across Availability Zones.
- Examined route tables, the internet gateway, and the S3 gateway endpoint shown in the resource map.
- Reviewed DNS support and hostname settings during creation.

## Lab evidence

### VPC creation

![Redacted VPC creation workflow showing success](vpc-creation.png)

### Resource map

![Cropped VPC resource map showing subnets, routes and network connections](resource-map.png)

The screenshots show the successful creation workflow and part of the resource map. Resource identifiers were covered and the console header was cropped out.

## Troubleshooting approach

If an instance cannot reach its intended destination, I would check its subnet's route table, the relevant gateway or endpoint, security group rules, and network ACLs. I would verify the intended traffic path before making changes.

## What I learned

This lab helped me understand how a VPC organizes network resources and how subnet placement and routing affect connectivity.

## Reference

[Amazon VPC documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

This was a guided educational lab. No live resources or credentials are included.
