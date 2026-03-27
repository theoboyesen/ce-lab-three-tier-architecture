# Network Design

## VPC

* CIDR: 10.0.0.0/16
* DNS enabled

---

## Subnet Design

| AZ | Tier         | CIDR        | Type    |
| -- | ------------ | ----------- | ------- |
| 1A | Public (ALB) | 10.0.1.0/24 | Public  |
| 1A | App          | 10.0.2.0/24 | Private |
| 1A | Data         | 10.0.3.0/24 | Private |
| 1B | Public (ALB) | 10.0.4.0/24 | Public  |
| 1B | App          | 10.0.5.0/24 | Private |
| 1B | Data         | 10.0.6.0/24 | Private |

---

## Routing

### Public Subnets

* Route → Internet Gateway

### Application Subnets

* Route → NAT Gateway

### Data Subnets

* No internet route (fully isolated)

---

## Design Decisions

* Separate subnets per tier for isolation
* Multi-AZ for resilience
* NAT used for secure outbound traffic
* No direct internet access for sensitive tiers
