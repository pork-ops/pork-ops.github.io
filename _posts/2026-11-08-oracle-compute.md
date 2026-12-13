---
layout: post
title: "Oracle compute"
date: 2026-11-08 10:00:00 +0200
categories: oracle
lang: en
permalink: /2026/11/08/oracle-compute/
---


Oracle Compute lets you provision and manage instances. It is the equivalent of EC2; see [Overview of Compute](https://docs.oracle.com/en-us/iaas/Content/Compute/Concepts/computeoverview.htm). The first classification is between:
- Bare metal: you get a full physical host. This avoids the need to share infrastructure for security or compliance reasons.
- Virtual machine: you get a virtual machine on a physical host that runs more virtual machines than yours. This means, the underlying hardware is shared.

Then we have three instance options:
- Burstable instances: as in AWS, they have a burst option available so more CPU can be used for small periods of time.
- Shielded instances: hardened systems that prevent against boot level malicious attacks. See more in [Shielded instances](https://docs.oracle.com/en-us/iaas/Content/Compute/References/shielded-instances.htm).
- Extended memory VMs: instances with more memory than usual, simply, large. I am surprised this is a "feature", looks just a larger instance.

Shape families include Standard, DenseIO, GPU, HPC, and Optimized. With a flexible shape, you choose the number of OCPUs and the amount of memory instead of selecting a fixed size.

Capacity types describe how host capacity is allocated:

- On-demand: the default, pay-as-you-go option. Capacity is not guaranteed for large launch requests.
- Preemptible: cheaper capacity that can be reclaimed, terminating the instance. Use it for interruptible workloads; it is similar to AWS Spot instances.
- Reserved: capacity set aside for future launches; it is not a pricing discount by itself.
- Dedicated: VM instances run on single-tenant physical servers for isolation or host-based licensing. This is different from bare metal, where you receive the physical server itself.

Similar to EC2, Oracle also has Autoscaling based on several metrics.

Have you ever received one of those EC2 notifications requiring you to reboot an instance? Oracle handles host maintenance through migrations: [Moving an instance](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/movinganinstance.htm). Live Migration copies the memory and virtual components to a new host while the VM keeps running. It is only supported for some VM shapes; otherwise OCI uses reboot migration, which causes a short outage.

# Oracle Functions
This is the same general model as AWS Lambda. Functions support code-based functions and container image-based functions.

# Oracle Container Instances
Oracle Container Instances is a serverless container runtime, roughly comparable to ECS Fargate. You provide an image and resource shape; OCI runs the container without exposing worker nodes or an instance fleet to manage. For more control over worker nodes, use Compute directly or OKE.

When you run workloads this way, you specify the shape and resources (OCPUs and memory); see [Container Instances shapes](https://docs.oracle.com/en-us/iaas/Content/container-instances/overview-of-container-instances.htm#shapes).

# Oracle Kubernetes Engine (OKE)
Oracle Kubernetes Engine (OKE) is the OCI equivalent of EKS. Oracle manages the control plane in the OKE service tenancy. There are two cluster types:
- Basic ones: limited set of features.
- Enhanced ones: full set of features, see more in [Enhanced clusters](https://docs.oracle.com/en-us/iaas/Content/ContEng/Concepts/contengclustersnodes.htm#contengclustersnodes_topic-Enhanced-clusters).

A node pool is a subset of worker nodes within a cluster that all have the same configuration. Node pools enable you to create pools of machines within a cluster that have different configurations. When creating a node pool with OKE, you specify that the worker nodes in the node pool are to be created as one or other of the following:
- Virtual nodes: fully managed by Oracle. Virtual nodes provide a 'serverless' Kubernetes experience, enabling you to run containerized applications at scale without the operational overhead of upgrading the data plane infrastructure and managing the capacity of clusters. You can only create virtual nodes in enhanced clusters.
- Managed nodes: running on compute instances (either bare metal or virtual machine) in your tenancy, and at least partly managed by you. As you are responsible for managing managed nodes, you have the flexibility to configure them to meet your specific requirements. You are responsible for upgrading Kubernetes on managed nodes, and for managing cluster capacity. You can create managed nodes in both basic clusters and enhanced clusters.

Virtual nodes are serverless Kubernetes worker capacity: resource requests are specified at pod level and Oracle manages the data plane. They are not a Karpenter equivalent, and the Kubernetes Cluster Autoscaler is not supported with virtual nodes. Managed nodes run on Compute instances in your tenancy and leave you with more data-plane responsibilities. See [comparing virtual with managed nodes](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengcomparingvirtualwithmanagednodes_topic.htm). Self-managed nodes are Compute instances or instance pools that you create and maintain yourself, and require an enhanced cluster.
