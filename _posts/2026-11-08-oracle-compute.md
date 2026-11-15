---
layout: post
title: "Oracle compute"
date: 2026-11-08 10:00:00 +0200
categories: oracle
lang: en
permalink: /2026/11/08/oracle-compute/
---


Oracle offers compute through this service. You spin up instances through this service. This is the equivalent to EC2, more info in [Overview of Compute](https://docs.oracle.com/en-us/iaas/Content/Compute/Concepts/computeoverview.htm). The first classification is between:
- Bare metal: you get a full physical host. This avoids the need to share infrastructure for security or compliance reasons.
- Virtual machine: you get a virtual machine on a physical host that runs more virtual machines than yours. This means, the underlying hardware is shared.

Then we have 3 different instance features you can rely on (this means special instances with these):
- Burstable instances: as in AWS, they have a burst option available so more CPU can be used for small periods of time.
- Shielded instances: hardened systems that prevent against boot level malicious attacks. See more in [Shielded instances](https://docs.oracle.com/en-us/iaas/Content/Compute/References/shielded-instances.htm).
- Extended memory VMs: instances with more memory than usual, simply, large. I am surprised this is a "feature", looks just a larger instance.

They have also shape types, which is pretty straightforward: Standard shapes, DenseIO shapes, GPU shapes and High performance computing (HPC) and optimized shapes. Lastly, there is a special shape, which is flexible shape, in this mode you pick the number of OCPUs and the amount of memory allocated to an instance and Oracle does it for you. Finally, the capacity types, which define what warranties your instance has in relation to how it runs:
- On-demand capacity: you pay for what you use. There may be shortage of a given instance type at a given moment, preventing you from spinning up a new instance.
- Preemptible capacity: this is the same as AWS Spot instances. You may get an interruption, causing you to lose access to the instance. They are cheaper. Perfect for non-critical stuff that can be stopped and restarted.
- Reserved capacity: this ensures you are able to launch the given instance (vs on-demand).
- Dedicated capacity: dedicated physical servers just for you for compliance and security reasons (see bare metal).

Similar to EC2, Oracle also has Autoscaling based on several metrics.

Have you ever received one of those EC2 notifications requiring you to reboot an instance? Well Oracle manages that through something called migrations: [Moving an instance](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/movinganinstance.htm). Basically, they offer something called Live Migration, which copies the memory and data from the old instance, being able to stop the old one and start running the copy without the need for a reboot. If this fails they fallback to the standard reboot we see in AWS.

# Oracle Functions
This is the same as AWS Lambda. They support code-based functions and container image-based functions.

# Oracle Container Instances
This was an actual surprise! So Oracle offers a serverless container orchestration, this is, the same as ECS Fargate. You just request to run a given image and you will get it running. However, there is no approach where you also manage the underlying infrastructure. This means, if you want to run your own compute (instances) you will need to orchestrate yourself the workloads. To be honest, this may be a great idea. I always found EC2 launch type in EC2 really confusing: it mixes EC2 ASGs, Capacity providers, ECS task definitions... From my point of view, you either want to manage it, and you go through K8s, or you don't want to manage anything at all, and you go through Serverless. Not offering a non-serverless container approach other than k8s feels to me like making things straight and clear to customers.

When you run workloads this way, you must specify the shape you want, in a flexible way (number of OCPUs and memory, see [container instances shapes](https://docs.oracle.com/en-us/iaas/Content/container-instances/overview-of-container-instances.htm#shapes)) and you will get your image running.

# Oracle Kubernetes Engine (OKE)
Oracle allows you to run Kubernetes clusters similar to the other cloud providers (this is the same as EKS). They manage the control plane for you in the OKE service tenancy. They offer two types of clusters:
- Basic ones: limited set of features.
- Enhanced ones: full set of features, see more in [Enhanced clusters](https://docs.oracle.com/en-us/iaas/Content/ContEng/Concepts/contengclustersnodes.htm#contengclustersnodes_topic-Enhanced-clusters).

A node pool is a subset of worker nodes within a cluster that all have the same configuration. Node pools enable you to create pools of machines within a cluster that have different configurations. When creating a node pool with OKE, you specify that the worker nodes in the node pool are to be created as one or other of the following:
- Virtual nodes: fully managed by Oracle. Virtual nodes provide a 'serverless' Kubernetes experience, enabling you to run containerized applications at scale without the operational overhead of upgrading the data plane infrastructure and managing the capacity of clusters. You can only create virtual nodes in enhanced clusters.
- Managed nodes: running on compute instances (either bare metal or virtual machine) in your tenancy, and at least partly managed by you. As you are responsible for managing managed nodes, you have the flexibility to configure them to meet your specific requirements. You are responsible for upgrading Kubernetes on managed nodes, and for managing cluster capacity. You can create managed nodes in both basic clusters and enhanced clusters.

Interestingly, it feels like they change the naming vs other cloud providers, where managed goes towards provider managed while here it is the other way around. Also, it's interesting the basic offering only allows you to use managed nodes, which seem to require more effort than the virtual nodes approach. From my point of view, it looks like Virtual nodes offer a managed Karpenter equivalent EKS setup while Managed nodes sounds like it will require more effort to perform things like upgrades. See more in [comparing virtual with managed nodes](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengcomparingvirtualwithmanagednodes_topic.htm). They also allow self-managed nodes, which are worker nodes hosted on a compute instance (or instance pool) that you've created yourself in Compute service, rather than on a compute instance that OKE has created for you.
