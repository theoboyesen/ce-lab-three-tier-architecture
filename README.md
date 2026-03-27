# 3-Tier Application Architecture on AWS

## Overview

This project implements a complete **3-tier architecture** on AWS, demonstrating best practices for **scalability, security, and network isolation**.

The architecture is deployed inside a VPC and spans **two Availability Zones** for high availability and fault tolerance.

---

## Why 3-Tier Architecture?

A 3-tier architecture separates concerns into distinct layers:

* **Presentation Tier** → Handles user requests (ALB)
* **Application Tier** → Processes logic (EC2 instances)
* **Data Tier** → Stores data (database placeholder)

### Benefits:

* Improved security through isolation
* Independent scaling of tiers
* Easier maintenance and debugging
* Reduced blast radius

---

## Architecture Overview

* VPC: `10.0.0.0/16`
* Multi-AZ deployment (eu-north-1a, eu-north-1b)
* 6 subnets (public + private per tier)

### Tiers:

**Tier 1 – Presentation**

* Application Load Balancer (public subnets)

**Tier 2 – Application**

* EC2 instances (private subnets)

**Tier 3 – Data**

* Database placeholder (private isolated subnets)

---

## Traffic Flow

1. User → Internet → ALB
2. ALB → Application EC2 instances
3. Application → Data tier
4. Response flows back through same path

---

## Security Considerations

* Only ALB is publicly accessible
* Application tier has no public IPs
* Data tier fully isolated
* Security groups enforce least privilege:

  * ALB → App only
  * App → Data only

---

## Future Improvements

* Auto Scaling Groups
* HTTPS with ACM
* Replace DB placeholder with RDS
* Multi-AZ NAT Gateway
* CI/CD pipeline

---

## Summary

This architecture demonstrates a secure, scalable, and production-style deployment using AWS core services while remaining cost-efficient and easy to understand.

# Submit