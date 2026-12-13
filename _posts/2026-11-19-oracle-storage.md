---
layout: post
title: "Oracle storage"
date: 2026-11-19 10:00:00 +0200
categories: oracle
lang: en
permalink: /2026/11/08/oracle-storage/
---


Oracle offers different storage services for data. We will cover them trough this post.

# Local NVMe

# Object Storage
- Tiers (standard, IA, archived (check time for restoration), auto-tearing), life cycle management
- Example url: namespaces (1 per tenant?), bucket name (unique per tenant!), prefix, object
- Versioning
- Data encryption

# Block volume
- Tiers (Low cost, balanced, higher performance, ultra high performance, auto-tune performance).
- Encryption at rest and transit
- Disks are shareable
- Resizing (online and offline)
- Replication of block volumes (async)
- Volume groups
- Backup policies


# File storage
Distributed file systems
NFSv3 
snapshots
encryption at rest and in-transit

# Data migration services
- Data transfer disk
- Data transfer appliance

# Dynamic groups and policies
