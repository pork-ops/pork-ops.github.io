---
layout: post
title: "Oracle governance"
date: 2026-12-15 10:00:00 +0200
categories: oracle
lang: en
permalink: /2026/11/08/oracle-governance/
---


Oracle offers, like the other Cloud providers, different governance tools. We will go trough them in this post. 

# Shared security model

# Infrastructure protection
- Web Application firewall (WAF)
- Network firewall 

# Shielded instances
This includes secure boot. 

# OS management
Handle patching for thousends of machines. 

# Cloud Guard
- Targets
- Detectors
- Problems
- Responders
This includes auto-remedation. 

# Security Zones and Security advisor
- Security Zones defines a compartament where you can't disable security. You set policies to be applied and the service evaluate the compartament against them. 
- Security advisor provides a central place to review different security data from other services, including clou guard and security zones. 

# Vault
- Vault key management
- Vault secrets management
Uses an Hardware Security Module (HSM), with certification FIPS 140-2 Security Level 3. 

# Certificates