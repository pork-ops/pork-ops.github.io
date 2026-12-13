---
layout: post
title: "Oracle storage"
date: 2026-11-19 10:00:00 +0200
categories: oracle
lang: en
permalink: /2026/11/19/oracle-storage/
---

Oracle provides storage for ephemeral local data, objects, persistent block devices, and shared files. The right choice mostly depends on access pattern and durability.

# Local NVMe

Local NVMe is available with some DenseIO and HPC shapes. It offers very high local I/O, but it is ephemeral: data can be lost when the instance is terminated or moved. Use it for cache, scratch space, or rebuildable data—not as the source of truth.

# Object Storage

Object Storage is durable, regional object storage. The hierarchy is `namespace / bucket / object`; prefixes simulate folders. Each tenancy has one immutable namespace, and bucket names are unique within that namespace. An API path looks like `https://objectstorage.<region>.oraclecloud.com/n/<namespace>/b/<bucket>/o/<object>`; see [Object Storage namespaces](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/understandingnamespaces.htm).

- Tiers: Standard, Infrequent Access, and Archive. Infrequent Access has a 31-day minimum and retrieval fees; Archive has a 90-day minimum and must be restored before reading, with restoration taking at most an hour. See [storage tiers](https://docs.oracle.com/en-us/iaas/Content/Object/Concepts/understandingstoragetiers.htm).
- Auto-Tiering moves objects from Standard to Infrequent Access based on access patterns.
- Lifecycle rules can transition or delete objects, versions, and failed multipart uploads; see [Object Lifecycle Management](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/usinglifecyclepolicies.htm).
- Versioning keeps previous object versions. Objects are encrypted at rest by default; you can use a Vault key for customer-managed encryption.

# Block volume

Persistent block storage for Compute instances. Performance levels are Lower Cost, Balanced, Higher Performance, and Ultra High Performance; performance can be changed after creation and supports dynamic scaling. See [Block Volume performance](https://docs.oracle.com/en-us/iaas/Content/Block/Concepts/blockvolumeperformance.htm).

- Volumes and backups are encrypted at rest by default; you can use a customer-managed Vault key. In-transit encryption is available for supported volume attachments.
- Volumes can be expanded online or offline, but not shrunk. The filesystem and partition may still need to be extended in the guest OS.
- A volume can be attached to multiple instances. Read/write sharing requires a cluster-aware filesystem because Block Volume does not coordinate concurrent writes; see [attaching a volume to multiple instances](https://docs.oracle.com/en-us/iaas/Content/Block/Tasks/attach-to-multiple-instances-compute-volume-attachment.htm).
- Volume groups provide crash-consistent operations across several volumes. Backups can be manual or policy-based, and volumes or volume groups can be replicated asynchronously to another region; see [volume groups](https://docs.oracle.com/en-us/iaas/Content/Block/Concepts/volumegroups.htm).

# File storage

File Storage is a distributed, shared filesystem exposed through NFSv3 with POSIX semantics. It supports copy-on-write snapshots and policy-based snapshots; see [File Storage snapshots](https://docs.oracle.com/en-us/iaas/Content/File/Tasks/managingsnapshots.htm).

Data is encrypted at rest. In-transit encryption is available using `oci-fss-utils` or `stunnel`; see [File Storage security](https://docs.oracle.com/en-us/iaas/Content/File/Concepts/securitylayers.htm).

# Data migration services

When the network is too slow or expensive for a bulk move, [OCI data transfer options](https://docs.oracle.com/en/solutions/learn-migrate-app-data-to-cloud/data-migration-options.html) provide:

- Data Transfer Disk: encrypted disks shipped to Oracle for import or export.
- Data Transfer Appliance: a larger, encrypted appliance for bulk migration.

# Dynamic groups and policies

This is an IAM pattern rather than a storage type. Put instances in a [dynamic group](https://docs.oracle.com/en-us/iaas/Content/Identity/Tasks/managingdynamicgroups.htm) and grant that group an IAM [policy](https://docs.oracle.com/en-us/iaas/Content/Identity/Concepts/policies.htm). Instances can then access Object Storage or other services through instance principals, without embedding a user API key.
