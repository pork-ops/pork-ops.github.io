---
layout: post
title: "Oracle security"
date: 2026-12-13 10:00:00 +0200
categories: oracle
lang: en
permalink: /2026/12/13/oracle-security/
---

OCI security is a shared responsibility: Oracle secures the underlying cloud infrastructure, while you secure identities, configurations, workloads, and data. See the [OCI security overview](https://docs.oracle.com/en-us/iaas/Content/Security/Concepts/security_overview.htm).

# Shared security model

Oracle handles the facilities, hardware, and core cloud platform. You handle IAM, network rules, OS and application patching, secrets, and the secure configuration of your resources. The boundary changes with the service and deployment model.

# Infrastructure protection

- [Web Application Firewall (WAF)](https://docs.oracle.com/en-us/iaas/Content/WAF/Concepts/overview.htm): layer-7 protection for HTTP/S applications, including rules for unwanted or malicious web traffic.
- [Network Firewall](https://docs.oracle.com/en-us/iaas/Content/network-firewall/overview.htm): a managed next-generation, stateful firewall for traffic inspection between networks, with intrusion detection/prevention capabilities.

# Shielded instances

[Shielded instances](https://docs.oracle.com/en-us/iaas/Content/Compute/References/shielded-instances.htm) harden the boot path with Secure Boot and measured boot features, helping protect against boot-level tampering. They require compatible shapes and images.

# OS management

[OS Management Hub](https://docs.oracle.com/en-us/iaas/osmh/doc/) centrally manages package updates and patches across OCI, on-premises, and supported third-party environments. It supports scheduled update jobs, reports, and Oracle Ksplice for selected zero-downtime kernel and user-space patches. The older OS Management service reached end of life in 2025.

# Cloud Guard

[Cloud Guard](https://docs.oracle.com/en-us/iaas/Content/cloud-guard/using/cg-concepts.htm) monitors OCI resources and activity for security problems:

- Targets define the compartments being monitored.
- Detector recipes contain configuration and activity checks.
- Problems are findings created when a detector rule matches.
- Responder recipes define manual or automatic remediation actions. Automatic responders need appropriate IAM permissions, so review them before enabling.

# Security Zones and Security Advisor

- [Security Zones](https://docs.oracle.com/en-us/iaas/Content/security-zone/using/security-zones.htm) associate a compartment with a recipe of enforced policies. Resource operations that violate a policy are denied.
- [Security Advisor](https://docs.oracle.com/en-us/iaas/Content/SecurityAdvisor/Concepts/securityadvisoroverview.htm) provides secure creation workflows for resources such as buckets, volumes, filesystems, and instances. It is not a central findings dashboard like Cloud Guard.

# Vault

- [Vault](https://docs.oracle.com/en-us/iaas/Content/Security/Concepts/security_features.htm) manages encryption keys and secrets. Keys are stored in highly available HSMs certified to FIPS 140-2 Security Level 3; secrets are encrypted with master keys but are not stored inside the HSM.
- Use keys for customer-managed encryption and rotation; use secrets for passwords, tokens, and other credentials.

# Certificates

[Certificates](https://docs.oracle.com/en-us/iaas/Content/certificates/overview.htm) manages TLS certificates, certificate authorities, and CA bundles. Certificates issued and managed by the service can be configured for automatic renewal; imported certificates still need external renewal.
