---
layout: post
title: "Oracle networking"
date: 2026-11-04 10:00:00 +0200
categories: oracle
lang: en
permalink: /2026/11/04/oracle-networking/
---


# VCNs
Virtual cloud networks (VCNs) are the network container where you create subnets and control traffic. They are the OCI equivalent of AWS VPCs: a VCN has one or more subnets and CIDR blocks. See [Overview of VCNs and subnets](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/Overview_of_VCNs_and_Subnets.htm).

Each VCN has one or more subnets. A subnet can be public or private; the route table decides where traffic leaving the subnet goes. See [managing route tables](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/managingroutetables.htm).

# VNICs
VNICs are the virtual network interfaces attached to instances and other resources. They hold private and, when assigned, public IP addresses. They are the OCI equivalent of AWS ENIs.

# Egress traffic from the VCNs
The common paths to the internet are:

- Internet gateway: for resources with public IP addresses in public subnets. Connections can be initiated from the subnet or from the internet, subject to route and security rules.
- NAT gateway: for resources in private subnets. They can initiate outbound internet connections without public IP addresses; unsolicited inbound connections are not allowed.

# Accessing Oracle Cloud services
There are three common ways to access OCI services without going through the public internet:

- Private endpoint: a private IP for a specific supported resource. See [supported private endpoints](https://www.oracle.com/cloud/networking/private-endpoint/supported-services/).
- Private Service Access (PSA): private access to an entire supported service.
- Service gateway: private access from a VCN to supported Oracle services in the region. See [service gateway and PSA supported services](https://www.oracle.com/cloud/networking/private-service-access/service-gateway-and-psa-supported-services/).

The distinction is:
1. Private Endpoint:  Private access to a specific resource.
2. Private Service Access (PSA) Endpoint: Private IP access to an entire OCI service.
3. Service Gateway: Private routing to multiple OCI services through the Oracle Services Network.

# Connecting different VCNs
You can use VCN peering or a Dynamic Routing Gateway (DRG):

- Peering: local peering connects VCNs in the same region; remote peering connects VCNs across regions.
- DRG: the hub for many VCNs and for on-premises connectivity through FastConnect or VPN. A DRG supports up to 300 VCN attachments, so it is the better fit for many-to-many connectivity. See [VCN peering](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/VCNpeering.htm).

# Load Balancers
The Load Balancer service is a proxy for layer 7 (HTTP/HTTPS) and layer 4 (TCP) traffic. It supports SSL offload, public or private load balancers, and configurable bandwidth; see [changing Load Balancer bandwidth](https://docs.oracle.com/en-us/iaas/Content/Balance/Tasks/managingloadbalancer_topic-Changing_the_Load_Balancer_Bandwidth.htm).

The Network Load Balancer is a layer-4 pass-through service rather than a proxy and can preserve the client source IP.

# Connect to your VCNs
You can use two options:
- FastConnect: a dedicated private connection between an on-premises network and OCI, equivalent to AWS Direct Connect.
- Site-to-site VPN: an IPsec VPN over the internet between the on-premises network and OCI.

# Firewalls
Oracle offers two virtual firewall features to control traffic at the packet level:
- Security lists: ingress and egress rules applied to every VNIC in an associated subnet. See [security lists](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/securitylists.htm).
- Network security groups: rules applied to selected VNICs/resources rather than the whole subnet. Use them when the resource supports them.

Rules can be stateful or stateless. Stateful rules automatically allow return traffic; stateless rules require the reverse direction to be allowed explicitly. With no matching allow rule, traffic is denied.
